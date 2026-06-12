# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-srv.h

## Purpose

This header defines private server-side RTRS structures, states, stats, and cross-file declarations used by the server implementation, server sysfs, server stats, and server trace code.

## Important APIs/Data Structures

- `enum rtrs_srv_state` represents path lifecycle states: connecting, connected, closing, and closed.
- `struct rtrs_srv_stats_rdma_stats` and `struct rtrs_srv_stats` hold per-CPU read/write counters and the owning path pointer.
- `struct rtrs_srv_con` embeds common `struct rtrs_con` and adds a wait list for responses blocked by send queue pressure.
- `struct rtrs_srv_op` is the in-flight operation object passed to upper layers; it tracks connection, message id, direction, read message, response WR/SGE, wait-list linkage, and status.
- `struct rtrs_srv_mr` owns one server memory registration, its SG table, invalidation CQE state, message id/offset cache, and optional IU for new-rkey messages.
- `struct rtrs_srv_path` embeds `struct rtrs_path` and adds server session pointer, close work, state lock, CQ vector, operation id table, percpu ref, MRs, DMA addresses, memory bit split, stats, sysfs kobject, and connection timeout.
- `struct rtrs_srv_sess` groups paths for one client, owns shared chunks, queue depth, device/sysfs state, paths UUID, context list entry, and upper-layer private pointer.
- `struct rtrs_srv_ctx` owns callbacks, IP/IB listener CM IDs, session list, and context mutex.
- `struct rtrs_srv_ib_ctx` holds global server listener state for IB-client device add/remove events.

## Control Flow

- `rtrs-srv.c` allocates `struct rtrs_srv_ctx`, then creates `struct rtrs_srv_sess` and `struct rtrs_srv_path` as clients connect.
- Each path allocates `struct rtrs_srv_con` objects in the embedded `struct rtrs_path::con` array and casts them with `to_srv_con()` in the C file.
- `rtrs_srv_update_rdma_stats()` is an inline fast path used by read/write processing to update per-CPU counters without central locking.
- Sysfs creation/destruction and stats formatting functions are declared here for use across `rtrs-srv.c`, `rtrs-srv-sysfs.c`, and `rtrs-srv-stats.c`.

## Dependencies

- Includes Linux device, refcount, and percpu headers plus shared `rtrs-pri.h`.
- Depends on common RTRS base structures, protocol constants, and RDMA/IB types from `rtrs-pri.h`.
- Uses kernel primitives embedded in structs: work structs, spinlocks, list heads, percpu refs, completions, kobjects, pages, devices, mutexes, and refcounts.

## Integration Points

- Public server API and callback types are declared in `rtrs.h`; this header provides the private implementation layout behind those opaque handles.
- `rtrs-srv-sysfs.c` uses the path/session/stats fields to expose server paths and stats through sysfs.
- `rtrs-srv-stats.c` uses stats declarations and the inline update-side layout.
- Trace code uses `struct rtrs_srv_op`, `struct rtrs_srv_con`, and `to_srv_path()` to snapshot response state.

## Risks

- `struct rtrs_srv_op` objects are reused by message id. The upper layer must finish each operation before the same id is reused by another request.
- `struct rtrs_srv_path` teardown waits on `ids_inflight_ref`; any path that forgets to put an op reference can hang close work.
- Stats memory is released by sysfs kobject release, so direct frees must account for whether kobjects were registered.
- Path/session counters and sysfs `dev_ref` must stay balanced across multi-path sessions.

## Test/Build Signals

- Build signal: server core, stats, sysfs, and trace files compile against a consistent private layout.
- Runtime signal: per-path stats update without central locks and sysfs release paths free per-CPU stats exactly once.
- Close signal: path close work can kill the percpu ref, wait for in-flight operations, and free `ops_ids`, MRs, connections, and session references.
