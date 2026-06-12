# Research: sources/linux/net/netfilter/ipvs/ip_vs_dh.c

## Purpose
`ip_vs_dh.c` implements the IPVS destination-hashing scheduler named `dh`. It maps the packet destination IP address to a fixed scheduler bucket and returns the real server assigned to that bucket, which is useful for cache clusters where traffic to the same origin destination should prefer the same cache server.

## Important APIs and Data Structures
- `struct ip_vs_dh_bucket` stores one RCU-protected `struct ip_vs_dest *` for a hash bucket.
- `struct ip_vs_dh_state` owns the per-service bucket array and an RCU head for delayed free.
- `IP_VS_DH_TAB_BITS`, `IP_VS_DH_TAB_SIZE`, and `IP_VS_DH_TAB_MASK` define the fixed hash table size, defaulting to 256 buckets.
- `ip_vs_dh_hashkey()` folds IPv4 or IPv6 addresses and hashes them into the bucket range.
- `ip_vs_dh_get()` returns the bucket destination under RCU.
- `ip_vs_dh_reassign()` redistributes all buckets across the current service destination list and holds each assigned destination.
- `ip_vs_dh_flush()` drops bucket destination references.
- `ip_vs_dh_schedule()` is the scheduler callback registered in `ip_vs_dh_scheduler`.

## Control Flow
When a service binds the `dh` scheduler, `ip_vs_dh_init_svc()` allocates `struct ip_vs_dh_state`, stores it in `svc->sched_data`, and calls `ip_vs_dh_reassign()` to populate every hash bucket by walking the service destination list cyclically. When destinations are added or removed, `ip_vs_dh_dest_changed()` rebuilds the entire bucket assignment from the service list. When the service is unbound, `ip_vs_dh_done_svc()` flushes bucket references and frees the state after an RCU grace period.

For each scheduled packet, `ip_vs_dh_schedule()` hashes `iph->daddr`, fetches the assigned destination, and rejects it if it is absent, unavailable, has non-positive weight, or carries `IP_VS_DEST_F_OVERLOAD`. Otherwise it returns that destination to the IPVS core, which creates or reuses the connection.

## Dependencies
The file depends on the IPVS scheduler API, `struct ip_vs_service`, `struct ip_vs_dest`, RCU destination pointers, IPVS destination flags and weights, Linux hash helpers, address-family conditionals for IPv6, module init/exit, and debug/error helpers from `<net/ip_vs.h>`.

## Integration Points
The scheduler registers through `register_ip_vs_scheduler()` at module init and unregisters through `unregister_ip_vs_scheduler()` at exit. `ip_vs_ctl.c` invokes the scheduler's `init_service`, `done_service`, `add_dest`, and `del_dest` callbacks as services and destinations change. `ip_vs_core.c` calls the `schedule` callback during connection creation for services configured with scheduler name `dh`.

## Risks
The fixed-size bucket table can create uneven assignment when destination counts do not divide bucket counts cleanly. Reassignment holds a reference for every bucket, so reference balancing in `ip_vs_dh_reassign()` and `ip_vs_dh_flush()` is critical. The scheduler does not fall back to another server when the hashed destination is overloaded or unavailable; it returns no destination so higher-level cache-bypass or ICMP/drop behavior must handle the miss. IPv6 hashing folds the address with XOR, which is simple and may collide for patterned addresses.

## Test and Build Signals
Build with and without `CONFIG_IP_VS_IPV6` and with non-default `CONFIG_IP_VS_DH_TAB_BITS`. Runtime tests should bind a service to `dh`, add and remove destinations, verify stable destination selection for repeated destination addresses, confirm bucket reassignment after destination changes, validate refusal of zero-weight, unavailable, and overloaded destinations, and exercise cache-bypass behavior when no hashed destination is usable.
