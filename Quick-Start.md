## 示例：    

    List<MyShard> myShards = Arrays.asList(
    		new MyShard("shard1"),
    		new MyShard("shard2"),
    		new MyShard("shard3")
    		);
    //hash值算法
    Hashing hashing = Providers.locateHashing("murmurhash");
    //分片策略，ketama实现了一致性hash环
    ShardPolicyFactory shardPolicyFactory = Providers.locateShardPolicyFactory("ketama");
    ShardPolicy<MyShard> shardPolicy = shardPolicyFactory.createShardPolicy(myShards, hashing);
    MyShard shard = shardPolicy.getShardInfo(SafeEncoder.encode("wwwjdcom"));
    System.out.println("look "+ shard.getName() +" "+ hashing.hash("wwwjdcom"));

[MyShard.java](https://github.com/zoeKai/consistenthash/wiki/Quick-Start#MyShard)

    class MyShard implements ShardInfo {
    
    	private String name;
    	
    	public MyShard(String name) {
    		super();
    		this.name = name;
    	}
    	
    	@Override
    	public int getWeight() {
    		return 1;
    	}
    
    	@Override
    	public String getName() {
    		return this.name;
    	}
    	
    }