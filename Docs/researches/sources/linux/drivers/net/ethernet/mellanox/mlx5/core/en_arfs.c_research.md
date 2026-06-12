# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_arfs.c

## Purpose
`en_arfs.c` implements accelerated Receive Flow Steering for mlx5e. It creates per-protocol flow tables, redirects TTC traffic to them, installs hardware rules that steer specific 5-tuples to direct RQs, updates rule destinations when RPS changes, and expires inactive rules.

## Important APIs/Data Structures
- `struct mlx5e_arfs_tables` owns four protocol tables, the aRFS lock, filter id allocator, workqueue, and enabled state bit.
- `struct arfs_table` wraps an mlx5 flow table, default rule, and hash buckets for software rule lookup.
- `struct arfs_tuple` stores ethertype, IP protocol, source/destination IPs, and source/destination ports.
- `struct arfs_rule` stores the target RX queue, RPS flow/filter ids, mlx5 rule handle, tuple, work item, and hash linkage.
- Public APIs include `mlx5e_arfs_create_tables()`, `mlx5e_arfs_destroy_tables()`, `mlx5e_arfs_enable()`, `mlx5e_arfs_disable()`, and `mlx5e_rx_flow_steer()`.

## Control Flow
Table creation allocates the aRFS root, initializes the lock and single-thread workqueue, creates flow tables for IPv4 TCP, IPv6 TCP, IPv4 UDP, and IPv6 UDP, creates match groups for exact 5-tuples plus a default group, and installs default TIR rules. Enabling redirects TTC destinations for the four traffic types to the aRFS tables and sets the enabled bit. Disabling clears the rules and returns TTC destinations to defaults.

`mlx5e_rx_flow_steer()` dissects an SKB, rejects unsupported ethertypes, encapsulated packets, and non-TCP/UDP protocols, finds or allocates a software rule under `arfs_lock`, updates the target queue if needed, queues work, and returns the filter id. Worker context adds a new hardware rule or modifies the existing rule destination, then expires old flows with `rps_may_expire_flow()`. Rule deletion and expiry remove hardware rules outside the spinlock and free software state.

## Dependencies
The file depends on Linux flow dissector and RPS APIs, mlx5 flow table/group/rule APIs, mlx5 TTC destination helpers, mlx5e RX resource TIR lookup, hash lists, spinlocks, and workqueues.

## Integration Points
The netdev `ndo_rx_flow_steer` path calls `mlx5e_rx_flow_steer()`. Flow-steering setup/teardown calls table create/destroy and enable/disable based on ntuple/aRFS configuration. TTC dispatch sends matching protocol traffic into aRFS tables, while default rules preserve RSS behavior for non-matching flows.

## Risks
Rule lookup hashes only ports before full tuple comparison, so collision handling must remain correct. Work items can race disable/destroy, requiring enabled-state checks and `cancel_work_sync()`. Hardware rule operations run outside the spinlock, so software state must be removed from hashes before freeing. Encapsulated traffic is intentionally unsupported. Default TIR setup notes it cannot use TTC default destination at creation time, making RX resource assumptions important.

## Test/Build Signals
Build signals include flow dissector, RPS, mlx5 flow steering, and RX resource APIs. Runtime signals include successful creation of four aRFS tables, TTC forwarding changes on enable/disable, `ndo_rx_flow_steer` returning stable filter ids, hardware rule add/modify counters (`arfs_add`, request in/out), expiry counter movement, and no pending work or leaked rules after disable/destroy.
