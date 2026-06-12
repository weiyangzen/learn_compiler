# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt.h

## Purpose

This header defines the private client-side RTRS types and internal function contracts shared by the client implementation, client stats, client sysfs, and client trace code. It extends the common RTRS path/connection model with client state, multipath policy, permits, request tracking, negotiated remote buffers, and per-path/session statistics.

## Important APIs/Data Structures

- `enum rtrs_clt_state` describes the client path lifecycle: connecting, connecting error, reconnecting, connected, closing, closed, and dead.
- `enum rtrs_mp_policy` selects path scheduling: round-robin, minimum inflight, or minimum latency.
- `struct rtrs_clt_stats`, `struct rtrs_clt_stats_pcpu`, and nested stats structs define reconnect, CPU migration, RDMA count/size, failover, and inflight accounting.
- `struct rtrs_clt_con` embeds `struct rtrs_con` and adds receive IUs, queue count, CPU affinity, a connection mutex, and CM error state.
- `struct rtrs_permit` stores selected connection type, CPU id, permit/memory id, and remote-buffer offset.
- `struct rtrs_clt_io_req` stores all request-local RDMA state: IU, SG list, SGEs, MR, invalidation completion, callback, direction, permit, refcount, and selected path/connection.
- `struct rtrs_rbuf` caches the server-exposed remote address and rkey for one permit slot.
- `struct rtrs_clt_path` embeds `struct rtrs_path` and adds client session backpointer, state waitqueue, request array, reconnect/close work, negotiated limits, server flags, sysfs kobject, stats, HCA display cache, and per-CPU multipath skip entries.
- `struct rtrs_clt_sess` is the client multipath session, with RCU path list, per-CPU current path pointers, path counters, permits, sysfs device, callbacks, and negotiated aggregate attributes.

## Control Flow

- `rtrs-clt.c` allocates and initializes `struct rtrs_clt_sess`, then creates `struct rtrs_clt_path` instances for each configured path.
- Each path allocates `struct rtrs_clt_con` entries under the embedded `struct rtrs_path::con` array, and each connection can be cast back through `to_clt_con()`.
- Permit storage is an array of variable-size records: `permit_size()` includes the caller PDU area, and `get_permit()` derives the indexed permit pointer.
- Request setup uses the permit `mem_id` to index both the per-path `reqs` array and the negotiated `rbufs` remote buffer table.
- Stats and sysfs functions declared here are called by the core client file but implemented in sibling compilation units.

## Dependencies

- Includes `<linux/device.h>` for sysfs/device integration and `rtrs-pri.h` for shared RDMA protocol types.
- Depends on Linux primitives embedded in the structs: waitqueues, mutexes, work structs, delayed work, atomics, completions, kobjects, percpu pointers, RCU pointers, scatterlists, and IB MRs.
- Depends on common `struct rtrs_path`, `struct rtrs_con`, `struct rtrs_iu`, and protocol constants from `rtrs-pri.h`.

## Integration Points

- Public API declarations live in `rtrs.h`; this header is the private bridge between that API and the client implementation.
- Client sysfs code uses path/session structs and the sysfs helper declarations to expose paths, reconnect knobs, multipath policy, and stats.
- Client stats code updates fields declared here from request completion and path failover code.
- Common RTRS helpers use `struct rtrs_path` and `struct rtrs_con`, while client code recovers client-specific wrappers with `to_clt_path()` and `to_clt_con()`.

## Risks

- Layout of `struct rtrs_permit` plus the caller PDU area is manually computed; changes must preserve `permit_size()` and `get_permit()` consistency.
- `struct rtrs_clt_io_req` has intertwined lifetime flags, refcount, MR invalidation, and callback ownership. Field changes can easily break completion ordering.
- RCU and per-CPU fields in `struct rtrs_clt_sess` and `struct rtrs_clt_path` require matching synchronization in path add/remove code.
- Stats pointers are per-path and per-CPU; sysfs release paths must not free them while stats files can still be active.
- `max_reconnect_attempts` is stored unsigned but setter/getter use signed values, relying on existing conventions for values such as `-1`.

## Test/Build Signals

- Build signal: client, client stats, and client sysfs objects compile against the same struct definitions without incomplete type or inline helper errors.
- Runtime signal: sysfs path files can read HCA, address, reconnect, multipath, and stats fields without dereferencing uninitialized members.
- IO signal: permit allocation indexes valid request and rbuf entries across all negotiated queue-depth values.
- Failure signal: reconnect and remove-path paths can transition states and free path resources without use-after-free under RCU or sysfs access.
