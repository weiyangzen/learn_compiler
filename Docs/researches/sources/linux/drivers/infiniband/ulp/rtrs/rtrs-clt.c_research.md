# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt.c

## Purpose

This file implements the RTRS client module. It opens one logical client session across one or more RDMA paths, negotiates remote server buffers, allocates permits for bounded in-flight IO, submits read/write requests with RDMA write-with-immediate, tracks completion and invalidation, performs multipath path selection, and handles reconnect/failover after CM, QP, heartbeat, or device errors.

## Important APIs/Data Structures

- Public exported client APIs are `rtrs_clt_open()`, `rtrs_clt_close()`, `rtrs_clt_get_permit()`, `rtrs_clt_put_permit()`, `rtrs_clt_request()`, `rtrs_clt_rdma_cq_direct()`, and `rtrs_clt_query()`.
- `struct rtrs_clt_sess` is the multipath session container. It owns the RCU path list, per-CPU round-robin path pointers, global queue depth and max IO size, permit bitmap, sysfs device, reconnect settings, and link-event callback.
- `struct rtrs_clt_path` is one RDMA path. It carries state, RDMA connections, negotiated `rbufs`, request array, reconnect/close/error work, heartbeat state through the embedded `struct rtrs_path`, stats, and sysfs identity.
- `struct rtrs_clt_io_req` is one in-flight request indexed by permit `mem_id`; it tracks IU buffer, scatterlist, fast-registration MR, completion callback, invalidation state, selected connection, and failover policy.
- `struct rtrs_permit` bounds client concurrency and encodes remote buffer identity/offset into immediate data through `mem_id` and `mem_off`.
- Client states are managed by `rtrs_clt_change_state*()` and include connecting, reconnecting, connected, closing, closed, and dead.

## Control Flow

- Module init initializes a shared RTRS PD pool, registers class `rtrs-client`, and creates `rtrs_client_wq`; module exit reverses that order.
- `rtrs_clt_open()` validates the pathname, allocates the session, allocates each initial path, establishes all RDMA connections with `init_path()`, creates path sysfs files, then allocates the session permit bitmap.
- Path setup runs through `init_conns()`, `create_cm()`, RDMA CM callbacks, `rtrs_rdma_conn_established()`, and `rtrs_send_path_info()`. Connection 0 negotiates queue depth, header size, max IO size, server flags, source address, and HCA identity.
- The client sends `RTRS_MSG_INFO_REQ`; `rtrs_clt_info_rsp_done()` validates `RTRS_MSG_INFO_RSP`, maps server `rtrs_sg_desc` entries into per-permit `rbufs`, posts receive WRs for all connections, marks the path connected, and starts heartbeat.
- `rtrs_clt_get_permit()` atomically reserves one permit bit and optionally waits on `permits_wait`; `rtrs_clt_put_permit()` clears it and wakes waiters.
- `rtrs_clt_request()` computes user header length, selects a connected path using round-robin, minimum-inflight, or minimum-latency policy, initializes the request, then dispatches to `rtrs_clt_read_req()` or `rtrs_clt_write_req()`.
- Write requests fast-register the user SG list when present, build `RTRS_MSG_WRITE` after the user payload, and RDMA-write data/control bytes into the selected server buffer with an IO-request immediate.
- Read requests fast-register a client buffer for server remote write, build `RTRS_MSG_READ` with an optional descriptor and invalidation flag, and RDMA-write the request header/control bytes to the server.
- Completion handling is centered on `rtrs_clt_rdma_done()`, `process_io_rsp()`, `rtrs_clt_rkey_rsp_done()`, and `complete_rdma_req()`. These decode immediate data, process optional server invalidation/new-rkey responses, locally invalidate MRs when needed, unmap SGs, update inflight state, and call the upper-layer confirmation callback.
- On connection, heartbeat, or work-completion errors, `rtrs_rdma_error_recovery()` moves a connected path to reconnecting and queues `err_recovery_work`; outstanding requests are completed without notification, retried on other connected paths, and only failed back to the caller if failover cannot submit them.

## Dependencies

- Uses common RTRS protocol and RDMA helpers from `rtrs-pri.h`, `rtrs.c`, and logging from `rtrs-log.h`.
- Uses client-private declarations and stats/sysfs hooks from `rtrs-clt.h`; stats and sysfs implementations are in sibling files not listed in this work item.
- Uses RDMA CM and IB verbs: `rdma_create_id`, `rdma_resolve_addr`, `rdma_connect_locked`, `rdma_disconnect`, QP/CQ helpers, `ib_alloc_mr`, `ib_map_mr_sg`, `IB_WR_REG_MR`, `IB_WR_LOCAL_INV`, and direct CQ polling.
- Uses Linux RCU lists, per-CPU storage, workqueues, waitqueues, bitmaps, kobjects/devices, random jitter, DMA mapping, and scatterlists.
- Trace integration depends on `rtrs-clt-trace.h`, which is included but outside the listed source set.

## Integration Points

- Upper layers call the exported client API from `rtrs.h`; callers provide link-event and request-completion callbacks.
- The server-side handshake must agree on `RTRS_MAGIC`, major protocol version, `queue_depth`, `max_hdr_size`, `max_io_size`, `RTRS_MSG_NEW_RKEY_F`, and buffer descriptors.
- Sysfs entry points `rtrs_clt_reconnect_from_sysfs()`, `rtrs_clt_create_path_from_sysfs()`, and `rtrs_clt_remove_path_from_sysfs()` let management add, remove, or reconnect paths.
- The common heartbeat code invokes `rtrs_clt_hb_err_handler()` and uses connection 0 for heartbeat immediate messages.
- Device event registration is installed through the shared PD pool `dev_pd_ops`, and memory-management extension support is checked before a client device is accepted.

## Risks

- State transitions are intentionally restrictive; adding a transition without considering close/reconnect races can leave paths stuck or double-freed.
- RCU path selection and per-CPU cached path pointers depend on the careful removal sequence in `rtrs_clt_remove_path_from_arr()`.
- Permit `mem_off` and server buffer offset encoding must fit into the 28-bit immediate payload; mismatches corrupt server-side `msg_id` and offset decoding.
- Fast-registration and invalidation are subtle. Missing `need_inval` handling, refcount updates, or DMA unmap paths can leak MRs, use stale rkeys, or complete requests twice.
- `rtrs_clt_stop_and_destroy_conns()` relies on ordering: expose non-connected state, synchronize RCU, disconnect/drain, failover outstanding requests, free request resources, then destroy CQs/QPs/CM IDs.
- Queue depth changes across reconnect are rejected and disable auto-reconnect, so server-side parameter drift can strand a path until manual recovery.

## Test/Build Signals

- Build signal: module compiles as the RTRS client and resolves exports from `rtrs.c`, `rtrs-clt-stats.c`, `rtrs-clt-sysfs.c`, and trace headers.
- Init signal: `class_register("rtrs-client")`, `alloc_workqueue("rtrs_client_wq")`, and shared PD initialization succeed.
- Connection signal: logs show successful CM establishment, info response processing, sysfs path creation, link `RECONNECTED`, and heartbeat activity.
- IO signal: `rtrs_clt_query()` returns queue depth/max IO size, request callbacks complete with status 0, and direct CQ polling returns completions on poll queues.
- Failure signal: forced disconnect or heartbeat loss should transition through reconnecting, fail over outstanding requests when another path is connected, and emit reconnect success/failure stats.
