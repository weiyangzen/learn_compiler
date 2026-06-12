# Research: sources/linux/net/ipv4/tcp_cong.c

## Purpose
`tcp_cong.c` provides the core pluggable TCP congestion-control registry and the built-in Reno implementation. It validates, registers, replaces, selects, initializes, cleans up, and exposes congestion-control algorithms to TCP sockets, sysctl, module autoloading, and BPF struct-ops users.

## Important APIs/data structures
- `tcp_cong_list` is the global RCU-protected list of registered `struct tcp_congestion_ops`; `tcp_cong_list_lock` protects mutation.
- Registry APIs include `tcp_register_congestion_control()`, `tcp_unregister_congestion_control()`, and `tcp_update_congestion_control()`.
- Lookup APIs include `tcp_ca_find()`, `tcp_ca_find_key()`, `tcp_ca_get_key_by_name()`, and `tcp_ca_get_name_by_key()`.
- Socket lifecycle APIs include `tcp_assign_congestion_control()`, `tcp_init_congestion_control()`, `tcp_cleanup_congestion_control()`, and `tcp_set_congestion_control()`.
- Policy/sysctl APIs include `tcp_set_default_congestion_control()`, `tcp_get_available_congestion_control()`, `tcp_get_default_congestion_control()`, `tcp_get_allowed_congestion_control()`, and `tcp_set_allowed_congestion_control()`.
- Core Reno helpers are `tcp_slow_start()`, `tcp_cong_avoid_ai()`, `tcp_reno_cong_avoid()`, `tcp_reno_ssthresh()`, and `tcp_reno_undo_cwnd()`.

## Control flow
Modules call `tcp_register_congestion_control()` with a completed ops table. The core validates required callbacks, hashes the fixed-size algorithm name into `ca->key`, rejects duplicates, and appends to the RCU list. Socket creation uses `tcp_assign_congestion_control()` to take the netns default, acquire the module/BPF owner, clear private state, and set ECN negotiation mode. Initialization calls the algorithm's `.init`, while close calls `.release` and drops the owner reference. Runtime selection through `tcp_set_congestion_control()` optionally autoloads a module, enforces restrictions, acquires ownership, and reinitializes the socket if needed. Reno helpers implement the fallback algorithm and are exported for other modules.

## Dependencies
The file depends on RCU lists, spinlocks, jhash, module autoloading, net namespace TCP defaults, ECN helpers, BPF module reference helpers, and TCP tracepoints. It exports several symbols to loadable congestion-control modules.

## Integration points
Every congestion-control file in this work item integrates here through `tcp_register_congestion_control()` and common Reno helpers. Sysctl code calls the default and allowed-list APIs. TCP state transitions call `tcp_set_ca_state()`, which invokes per-algorithm `.set_state` before updating `icsk_ca_state`. BPF struct-ops replacement uses `tcp_update_congestion_control()` to swap a registered implementation while keeping a same-name entry available.

## Risks
The registry depends on correct RCU discipline: readers traverse locklessly while registration/unregistration synchronize. Name hashing uses `sizeof(ca->name)` and `strlen(ca->name)`, so algorithm names must be stable and unique. Policy changes mutate `TCP_CONG_NON_RESTRICTED` flags globally, so sysctl writes affect future socket selection. Failing to acquire owner refs falls back or returns busy, which is important for module unload safety.

## Test/build signals
Build signals include exported symbols resolving for all congestion-control modules and BPF kfunc users. Runtime tests should verify algorithm registration/unregistration, duplicate-name/key rejection, module autoload on selection, restricted versus non-restricted selection policy, per-netns default setting, ECN negotiation for `TCP_CONG_NEEDS_ECN`, and Reno fallback behavior when owner acquisition fails.
