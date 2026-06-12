# Research: sources/linux/net/sunrpc/xprtmultipath.c

## Purpose
`xprtmultipath.c` manages `rpc_xprt_switch`, the SunRPC client abstraction for a set of transports to the same logical server. It handles switch allocation, reference counting, transport add/remove, active/offline accounting, duplicate-address checks, and iterator policies such as singular, round-robin, list-all, and list-offline.

## Important APIs/data structures
- Switch management: `xprt_switch_alloc()`, `xprt_switch_get()`, `xprt_switch_put()`, `rpc_xprt_switch_add_xprt()`, `rpc_xprt_switch_remove_xprt()`, `rpc_xprt_switch_get_main_xprt()`, and `xprt_multipath_cleanup_ids()`.
- Policy control: `rpc_xprt_switch_set_roundrobin()`.
- Address query: `rpc_xprt_switch_has_addr()`.
- Iterator APIs: `xprt_iter_init()`, `xprt_iter_init_listall()`, `xprt_iter_init_listoffline()`, `xprt_iter_rewind()`, `xprt_iter_xchg_switch()`, `xprt_iter_destroy()`, `xprt_iter_xprt()`, and `xprt_iter_get_next()`.
- `struct rpc_xprt_switch` owns an RCU-protected list of transports, a spinlock, a kref, active/total/unique-destination counters, a network namespace pointer, sysfs state, and iterator policy.
- `struct rpc_xprt_iter` stores an RCU switch pointer, cursor, and optional fixed iterator ops.

## Control flow
- `xprt_switch_alloc()` allocates a switch, initializes locks, kref, ID, counters, default singular iterator policy, sysfs switch object, adds the initial transport, sets unique destination count, and creates the initial xprt sysfs object.
- `rpc_xprt_switch_add_xprt()` verifies namespace compatibility, takes a transport reference, appends it with `list_add_tail_rcu()`, updates counters, and creates a sysfs child.
- `rpc_xprt_switch_remove_xprt()` removes an entry under lock, updates active and total counters, clears the switch namespace if empty, drops the transport reference, and leaves RCU readers protected.
- Iteration uses RCU read sections and `xprt_get()` to return stable transport references to callers.
- Singular iteration always returns the first active transport. Round-robin iteration advances a cursor and skips transports with queue length above the switch average. List-all and list-offline traverse active or inactive entries once.
- `xprt_iter_xchg_switch()` atomically swaps a new switch into an iterator and returns the old switch for `xprt_switch_put()`.

## Dependencies
- Generic transport reference management and state bits from `xprt.c`.
- Address comparison helpers from `linux/sunrpc/addr.h`.
- Linux RCU list traversal, spinlocks, atomics, krefs, and IDA.
- Sysfs setup/destroy hooks from `sysfs.h`.

## Integration points
- RPC clients use iterators to select a transport for new requests.
- Sysfs uses switch APIs to add transports and find the main transport for cloning connection parameters.
- `xprt.c` online/offline/delete helpers update `xps_nactive` and remove transports through switch APIs.
- Multipath policies affect queue distribution and failover behavior for transports sharing a client.

## Risks
- The source snapshot contains apparent duplicated lines, including duplicate `rcu_read_lock()` and a duplicated `return` in related transport code; this file should be compile-checked carefully.
- `xprt_switch_alloc()` calls `xprt_switch_alloc_id()` but does not visibly check the return value in this snapshot, so ID allocation failure could leave an invalid `xps_id`.
- Counter updates must match transport state transitions; double offline/remove operations can underflow `xps_nactive` or desynchronize sysfs-reported state.
- Iterators rely on RCU plus transport krefs; cursor values can become stale after removal and must be tolerated by current/next lookup helpers.
- Round-robin queue balancing depends on `xps_queuelen` and `xprt->queuelen` being updated consistently elsewhere.

## Test/build signals
- Tests should allocate a switch, add and remove transports, verify refcounts, confirm namespace mismatch rejection, and destroy with entries still present.
- Iterator tests should cover singular, round-robin, list-all, and list-offline behavior with active, offline, removed, and zero-reference transports.
- Runtime signals include accurate `num_xprts`, `num_active`, and `queue_len` in sysfs plus stable transport references returned by `xprt_iter_get_next()`.
