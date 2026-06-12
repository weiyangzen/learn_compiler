# Research: sources/linux/drivers/infiniband/ulp/iser/iser_verbs.c

## Purpose

`iser_verbs.c` owns the iSER initiator RDMA verbs and RDMA CM lifecycle. It creates per-device protection domains, per-connection CQs/QPs, fast registration pools, handles address/route/connection/disconnect/device-removal CM events, posts sends and receives, and releases RDMA resources during normal and error teardown.

## Important APIs/Data Structures

- Exported functions include `iser_alloc_fastreg_pool()`, `iser_free_fastreg_pool()`, `iser_release_work()`, `iser_conn_release()`, `iser_conn_terminate()`, `iser_conn_init()`, `iser_connect()`, `iser_post_recvl()`, `iser_post_recvm()`, `iser_post_send()`, and `iser_err_comp()`.
- Device management uses `struct iser_device` entries on `ig.device_list`, protected by `ig.device_list_mutex`, with refcounts by open iSER connections.
- Connection management uses `struct ib_conn` embedded in `struct iser_conn`, with RDMA CM ID, QP, CQ, device, fastreg pool, PI support, and registration CQE.
- CM private data negotiates zero-based VA and send-with-invalidate support using iSER CM header flags.

## Control Flow

`iser_connect()` initializes the connection state to pending, creates an RDMA CM ID, starts address resolution, optionally waits for `up_completion`, and links successful connections into `ig.connlist`. Address resolution selects or creates an `iser_device`, detects PI support, calculates SCSI SG and MR page limits, then resolves route. Route resolution creates CQ/QP resources, fills connection parameters, and calls `rdma_connect_locked()`. Established events query QP information, consume peer private-data flags, set `snd_w_inv`, mark the connection up, and complete the wait.

Disconnect, address-change, timewait, and device-removal events enter cleanup. Cleanup terminates the connection if needed, signals libiscsi failure when bound, frees QP/CQ and optionally RX descriptors/device references, then completes `ib_completion`. Explicit terminate marks the connection terminating, suspends the iSCSI queue, calls `rdma_disconnect()`, and drains the QP.

Send posting syncs the header DMA buffer for device access, prepares the final send WR, then chooses the first WR in a possible chain of local invalidation, MR registration, and send. Login and normal receive helpers build single-SGE receive WRs and post them to the QP.

## Dependencies

The file depends on RDMA CM, InfiniBand verbs, CQ pooling, workqueues, completions, the global iSER state declared in `iscsi_iser.h`, and lower memory registration structures shared with `iser_memory.c`. It calls libiscsi failure/suspend hooks during teardown.

## Integration Points

- Called by endpoint lifecycle in `iscsi_iser.c` and PDU send/receive code in `iser_initiator.c`.
- Allocates fast registration resources used by `iser_memory.c`.
- Registers asynchronous IB event handlers per device and QP event callbacks per connection.
- Provides the common error completion path used by command, control, Data-Out, login, and memory registration completions.

## Risks

- CM callbacks run asynchronously against libiscsi stop/disconnect paths; state mutex and completions must remain correctly ordered.
- Device removal returns nonzero from the CM callback and nulls `cma_id`; later release paths must not destroy it twice.
- QP send WR budgets and `iser_conn->max_cmds` derive from device caps and fixed formulas; underestimating can reduce queue depth, overestimating can fail QP creation.
- `iser_connect()` calls `iser_conn_release()` on early failures, so callers must not reuse the failed `iser_conn`.
- Fastreg pool free warns if regions remain registered, signaling potential task cleanup leaks.

## Test/Build Signals

- Build validates RDMA CM handler signatures, CQ pool API use, and QP init attributes including integrity flags.
- Runtime signals include successful RDMA address/route/established event sequence, negotiated invalidation mode, correct `up_completion` behavior for blocking and nonblocking connects, and clean disconnect/device-removal handling.
- Stress tests should include connection rejection, route errors, peer disconnect, device removal, and module unload with active or failed connections.
