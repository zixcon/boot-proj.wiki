1. spring cache是通过代理实现，所以boot入口类需要启用缓存和启用aop代理机制
1.1 @EnableCaching
1.2 @EnableAspectJAutoProxy(exposeProxy = true, proxyTargetClass = true)
proxyTargetClass启用cglib代理
exposeProxy暴露代理接口

2. 启用redis配置
2.1 实例化RedisConnectionFactory类
2.2 由于2.1会调用RedisConnection实例化，所以符合RedisAutoConfiguration启用条件自动实例化该类配置
@Configuration
@ConditionalOnClass({JedisConnection.class, RedisOperations.class, Jedis.class})
@EnableConfigurationProperties({RedisProperties.class})
public class RedisAutoConfiguration {...}

3. 集成spring cache + redis 需实例化CacheManager类
这里指定RedisTemplate实例参数
3.1 指定RedisTemplate实例参数，则使用jdk序列化机制。（存在\xac\xed\x00\x05t\x00字节码）
127.0.0.1:6379> keys *
1) "\xac\xed\x00\x05t\x00:com.holdon.redis.example.RedisExampleService.getName():1L|"
3.2 指定StringRedisTemplate实例参数，则使用String序列化机制。（为了便于解读，推荐使用这个）
27.0.0.1:6379> keys *
1) "1"
2) "EXAMPLE~keys"
3) "com.holdon.redis.example.RedisExampleService.getName():1L|"

4. 实际使用需要对缓存的值进行json序列化的解析，而不是String，这里需要自定义实例化StringRedisTemplate类
@Bean
    @ConditionalOnBean(StringRedisTemplate.class)
    public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory redisConnectionFactory) {
        StringRedisTemplate template = new StringRedisTemplate(redisConnectionFactory);
        // explicitly enable transaction support
        // template.setEnableTransactionSupport(true);
        template.setValueSerializer(jackson2JsonRedisSerializer());
        template.setHashValueSerializer(jackson2JsonRedisSerializer());
        return template;
    }

5. 自定义key生成机制
@Bean
    public KeyGenerator keyGenerator() {
        return (o, method, objects) -> {
            StringBuilder builder = new StringBuilder();
            builder.append(o.getClass().getName());
            builder.append(".");
            builder.append(method.getName());
            builder.append("():");
            for (Object obj : objects) {
                builder.append(obj.toString());
                builder.append("|");
            }
            return builder.toString();
        };