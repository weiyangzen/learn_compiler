# Research: sources/linux/drivers/net/team/team_mode_loadbalance.c

## Purpose
`team_mode_loadbalance.c` implements the team load-balance mode. It selects transmit ports by hashing packets with a configurable BPF function and either mapping hashes directly to enabled ports or through a user-configurable hash-to-port table. It also maintains per-hash and per-port traffic statistics exposed as team options.

## Important APIs/data structures
Private state lives in `struct lb_priv`, `struct lb_priv_ex`, `struct lb_port_priv`, `struct lb_port_mapping`, `struct lb_stats`, `struct lb_pcpu_stats`, and `struct lb_stats_info`. The hash table size is `LB_TX_HASHTABLE_SIZE` with 256 entries.

Important callbacks include `lb_transmit()`, `lb_receive()`, `lb_init()`, `lb_exit()`, `lb_port_enter()`, `lb_port_leave()`, and `lb_port_tx_disabled()`. User-visible options in `lb_options[]` include `bpf_hash_func`, `tx_method`, `tx_hash_to_port_mapping`, `tx_hash_to_port_mapping.port`, hash stats, port stats, and `stats_refresh_interval`.

## Control flow
Mode initialization allocates private extended state, initializes hash-to-port mappings and stats, registers options, and schedules stats refresh work. The default transmit method and BPF program determine how packet hashes map to ports.

Transmit computes a hash using the configured BPF function and selects a port through the active method. `hash` selection maps the hash into the team's TX-enabled port set, while `hash_to_port_mapping` uses per-hash RCU pointers configured by userspace. If no valid TX port is found, the skb is dropped; otherwise it is queued and per-CPU stats are updated.

Option setters compile or replace the BPF program, change the transmit method, set individual hash-to-port mappings, and adjust stats refresh interval. Port enter allocates per-port private stats and updates mapping state; port leave or TX disable nulls affected mapping entries. The delayed stats work aggregates per-CPU counters into option-visible snapshots.

## Dependencies
The file depends on the team mode and option APIs, classic socket filter/BPF program handling, RCU pointer updates, delayed work, per-CPU allocations, skb hashing and access, team port lookup helpers, and netdevice LAG type constants.

It relies on the team core to serialize option setters under RTNL, maintain TX-enabled port indexes, call port lifecycle hooks, and expose option arrays to generic netlink userspace.

## Integration points
The module registers the `loadbalance` mode and exports `MODULE_ALIAS_TEAM_MODE("loadbalance")` for autoloading. Userspace configures the BPF hash function and mapping/stat options through the team generic netlink option mechanism implemented by the core.

The data path integrates with lower devices through `team_dev_queue_xmit()` and with receive handling through `lb_receive()`, which accepts frames from team ports according to the mode policy.

## Risks
BPF program replacement is high risk because old programs, copied `sock_fprog_kern` data, and filter references must be freed only after no transmit path can use them. The mapping table stores RCU port pointers; port removal and TX disable must null entries before ports disappear.

Stats aggregation crosses per-CPU counters, delayed work, and option reads. Incorrect refresh locking or interval handling can expose inconsistent data or leave work running after mode exit. User-controlled hash-to-port mappings can point at disabled or removed ports unless validation and nulling stay correct.

## Test/build signals
Build signals include socket filter API availability, team option type compatibility, delayed-work callback signatures, and successful module registration. Runtime tests should cover default load balancing, BPF function set/get/free, invalid BPF programs, transmit method changes, hash-to-port mapping updates, port add/remove and TX-disable cleanup, stats refresh and option reads, interval changes, no-port drops, and traffic distribution across multiple ports.
