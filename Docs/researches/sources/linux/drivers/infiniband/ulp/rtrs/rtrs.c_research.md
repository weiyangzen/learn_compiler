# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs.c

## Purpose

This file implements common RTRS core helpers shared by client and server modules. It handles DMA-mapped information units, generic send/receive posting helpers, CQ/QP creation and destruction, heartbeat immediate messages, address parsing/formatting, and shared IB device/protection-domain pooling.

## Important APIs/Data Structures

- `rtrs_iu_alloc()` and `rtrs_iu_free()` allocate arrays of `struct rtrs_iu`, allocate per-IU buffers, DMA-map them, and install CQE callbacks.
- `rtrs_iu_post_recv()`, `rtrs_post_recv_empty()`, `rtrs_iu_post_send()`, and `rtrs_iu_post_rdma_write_imm()` wrap common IB receive/send/RDMA-write-with-imm work requests.
- `rtrs_cq_qp_create()` and `rtrs_cq_qp_destroy()` create/destroy CQs and RC QPs for an `rtrs_con`.
- Heartbeat helpers are `rtrs_init_hb()`, `rtrs_start_hb()`, `rtrs_stop_hb()`, and `rtrs_send_hb_ack()`.
- Address conversion helpers are `rtrs_addr_to_sockaddr()`, `sockaddr_to_str()`, and `rtrs_addr_to_str()`.
- Shared PD/device pool helpers are `rtrs_rdma_dev_pd_init()`, `rtrs_rdma_dev_pd_deinit()`, `rtrs_ib_dev_find_or_add()`, and `rtrs_ib_dev_put()`.

## Control Flow

- IU allocation creates `iu_num` buffers of a fixed size, maps each buffer for the requested DMA direction, assigns the done callback, and unwinds partially allocated arrays through `rtrs_iu_free()` on failure.
- Send helpers construct small stack WR/SGE objects and pass them through `rtrs_post_send()`, which can splice an optional head and tail WR chain.
- CQ/QP setup chooses between direct `ib_alloc_cq()` for poll queues and pooled CQs for interrupt/softirq style queues, then creates an RC QP bound to the connection's CM ID.
- Heartbeat work sends `RTRS_HB_MSG_IMM` on connection 0, tracks missed acknowledgments, updates `hb_last_sent`, and invokes the path-specific error handler after too many misses. A received heartbeat is answered with `RTRS_HB_ACK_IMM`.
- Address parsing accepts `gid:...` and `ip:...` strings, supports optional `src,dst` or `src@dst` input, and fills `struct rtrs_addr` source/destination sockaddr pointers.
- Device pooling looks up an existing `rtrs_ib_dev` by node GUID under a mutex, otherwise allocates a PD, runs module-specific init, adds it to the pool, and later deinitializes/deallocates on final kref put.

## Dependencies

- Includes Linux module and inet helpers plus private RTRS protocol/logging headers.
- Uses RDMA CM, IB verbs, DMA mapping, CQ pool APIs, krefs, mutexes, delayed work, socket address helpers, and kernel string/IP parsing.
- Exports symbols used by both `rtrs-clt.c` and `rtrs-srv.c`.

## Integration Points

- Client and server call IU helpers for info messages, request buffers, and rkey responses.
- Client and server both use CQ/QP helpers after RDMA address/connection setup and before posting protocol messages.
- Heartbeat setup is parameterized with client/server error handlers and workqueues.
- Public address conversion functions are exposed through `rtrs.h` for upper-layer configuration parsing and sysfs formatting.
- Shared PD pooling lets client/server modules register IB event handlers or capability checks through their own `rtrs_rdma_dev_pd_ops`.

## Risks

- IU allocation assumes all buffers in the array have the same DMA direction and size; freeing must use the same queue count and device.
- `rtrs_post_send()` links stack WRs into caller-provided chains. Callers must ensure the chain is valid for the duration of `ib_post_send()`.
- `rtrs_post_rdma_write_imm_empty()` decrements `sq_wr_avail` and only signals periodically; incorrect caller accounting can cause send queue starvation.
- Heartbeat uses connection 0 and shared immediate types. If receive reposting fails, the error handler closes/reconnects the whole path.
- Address parsing treats an input with no separator as destination-only and sets `addr->src = NULL`; callers must pass initialized storage for destination and handle a null source.
- Device pool lookup by node GUID assumes that is the intended identity for sharing PDs.

## Test/Build Signals

- Build signal: exported symbols resolve for RTRS client/server modules.
- DMA signal: IU allocation failure unwinds without leaked mappings, and post helpers reject zero-length send/SGE cases.
- Connection signal: CQ/QP creation succeeds with expected poll contexts and destroys cleanly on path teardown.
- Heartbeat signal: HB messages reset missed counters and measured latency; missed HB count eventually invokes the configured error handler.
- Address signal: `ip:IPv4`, `ip:IPv6`, and `gid:IPv6-like-GID` strings convert to sockaddrs and back to strings.
