# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-srv.c

## Purpose

This file implements the RTRS server module. It listens for RDMA CM connection requests, groups connections into sessions and paths, allocates server-side IO buffers, exposes those buffers to clients, processes client read/write requests received via RDMA write-with-immediate, calls upper-layer callbacks, sends responses, manages invalidation/rkey refresh, and tears down paths on disconnect or errors.

## Important APIs/Data Structures

- Public exported server APIs are `rtrs_srv_open()`, `rtrs_srv_close()`, `rtrs_srv_resp_rdma()`, `rtrs_srv_set_sess_priv()`, `rtrs_srv_get_path_name()`, and `rtrs_srv_get_queue_depth()`.
- Module parameters are `always_invalidate`, `max_chunk_size`, and `sess_queue_depth`; they shape memory registration, per-request buffer size, and concurrency.
- `struct rtrs_srv_ctx` owns listener CM IDs and the list of sessions for one server instance.
- `struct rtrs_srv_sess` represents one client session, owns shared chunks, paths, refcount, sysfs device state, callback private data, and queue depth.
- `struct rtrs_srv_path` embeds `struct rtrs_path` and owns server connections, state, ops-id table, MR table, DMA addresses, stats, sysfs kobject, and close work.
- `struct rtrs_srv_op` is the operation id passed to upper-layer `rdma_ev()` and later to `rtrs_srv_resp_rdma()`.
- `struct rtrs_srv_mr` tracks server MRs, SG tables, invalidation CQE state, message id/offset, and optional rkey response IU.

## Control Flow

- Module init validates parameters, initializes the shared PD pool, registers class `rtrs-server`, and creates `rtrs_server_wq`.
- `rtrs_srv_open()` allocates a context, stores callbacks, initializes global IB-server context, and registers an `ib_client`. The first IB device triggers listener creation for both IP and IB port spaces.
- Connection requests enter `rtrs_rdma_connect()`, which validates RTRS magic/version/cid counts, finds or creates a session by paths UUID, finds or allocates a path by session UUID, creates the requested connection, then accepts or rejects with `rtrs_msg_conn_rsp`.
- A new path allocation maps `sess_queue_depth` chunks of `max_chunk_size`, registers MRs, caches DMA addresses, allocates operation ids, initializes heartbeat, and attaches the path to the session.
- Connection 0 receives `RTRS_MSG_INFO_REQ`; `process_info_req()` validates the client pathname, creates sysfs files, moves the path to connected, starts heartbeat, notifies the upper layer, registers MRs, and sends `RTRS_MSG_INFO_RSP` descriptors.
- IO completions arrive in `rtrs_srv_rdma_done()` as `IB_WC_RECV_RDMA_WITH_IMM`. The server decodes immediate data into buffer id and offset, optionally performs local invalidation first, then calls `process_io_req()`.
- `process_io_req()` reads the embedded `RTRS_MSG_WRITE` or `RTRS_MSG_READ` header from the server buffer. Write requests pass incoming data/control to `ops.rdma_ev()`. Read requests pass a buffer the upper layer can fill and later respond to.
- `rtrs_srv_resp_rdma()` is called by the upper layer to finish an operation. It may send only an immediate response, send-with-invalidate, re-register a server MR and send a new rkey, or perform an RDMA write to the client's read buffer followed by a response immediate.
- Completion handling replenishes receive WRs, processes heartbeat immediates, replenishes send-queue availability, and drains queued responses when the send queue was full.
- `close_path()` moves a path to closing and queues close work. Close work stops heartbeat, disconnects/drains QPs, kills the percpu in-flight ref, removes sysfs, notifies disconnect, unmaps buffers, frees ids/connections, drops the shared IB device and session refs, and frees the path.

## Dependencies

- Uses common RTRS helpers and protocol definitions from `rtrs-pri.h`, `rtrs.c`, and logging from `rtrs-log.h`.
- Uses server-private declarations, stats update inline, and sysfs prototypes from `rtrs-srv.h`.
- Uses RDMA CM and IB verbs for listeners, CM accept/reject, QP/CQ creation, MRs, SG mapping, RDMA writes, send-with-invalidate, local invalidation, and registration WRs.
- Uses Linux workqueues, mutexes, spinlocks, refcounts, percpu refs, completions, kobjects/devices, scatterlists, page allocation, and module parameters.
- Uses tracing from `rtrs-srv-trace.h` in `send_io_resp_imm()`.

## Integration Points

- Upper-layer server users supply `struct rtrs_srv_ops` callbacks. `link_ev()` is called on first path connect and last path disconnect; `rdma_ev()` receives each IO operation.
- Client code must match the connection and info handshakes defined here, including paths UUID/session UUID, `first_conn`, queue depth, max IO size, and `RTRS_MSG_NEW_RKEY_F`.
- Server sysfs is created after the info request names the session path and is removed in close work.
- Common heartbeat uses connection 0 and closes the path through `rtrs_srv_hb_err_handler()` on missed heartbeats.
- Shared PD/device pooling uses `dev_pd_ops` to register/unregister IB event handlers.

## Risks

- `always_invalidate` changes the WR chain shape and MR count dramatically; response code must keep rkey response, re-registration, and invalidation ordering correct.
- Immediate-data decoding depends on `mem_bits` derived from queue depth and chunk size. Parameter validation must stay aligned with client encoding.
- Operation ids are protected by a percpu ref killed during close. Missing `rtrs_srv_put_ops_ids()` on an error path can hang teardown.
- Send queue exhaustion queues operations on `rsp_wr_wait_list`; incorrect `sq_wr_avail` accounting can starve responses or overrun the QP.
- Session/path creation is concurrent across CM events and protected by context/session mutexes. Address duplication and zombie connecting paths are explicitly handled and easy to regress.
- Close ordering is sensitive: QPs are drained before resource destruction, sysfs is removed before freeing stats/path memory, and session references are dropped only after path removal.

## Test/Build Signals

- Build signal: module compiles with exports consumed by upper layers and with server sysfs/stats/trace objects linked.
- Parameter signal: invalid `sess_queue_depth`, non-power-of-two or too-small `max_chunk_size`, and impossible immediate-data encodings reject module load.
- Listener signal: `rtrs_srv_open()` registers the IB client and creates IPv6/IP and AF_IB RDMA CM listeners when devices are present.
- Connection signal: clients receive accept responses with queue depth/max sizes, send info requests, and see server path sysfs entries appear.
- IO signal: write/read callbacks fire, `rtrs_srv_resp_rdma()` returns true for completed responses, stats counters advance, and trace `send_io_resp_imm` records response details.
- Failure signal: disconnect, device removal, malformed messages, WR failures, or heartbeat timeout close the path and emit a link disconnect when the last path goes down.
