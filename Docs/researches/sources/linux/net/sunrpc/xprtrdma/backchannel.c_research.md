# Research: sources/linux/net/sunrpc/xprtrdma/backchannel.c

## Purpose
`backchannel.c` implements reverse-direction RPC support for RPC/RDMA. It allocates and recycles backchannel request slots, receives incoming callback Calls from the server, hands them to the SunRPC backchannel service path, marshals callback replies, and sends them over the existing RDMA transport.

## Important APIs/data structures
- Setup and limits: `xprt_rdma_bc_setup()`, `xprt_rdma_bc_maxpayload()`, and `xprt_rdma_bc_max_slots()`.
- Reply path: `xprt_rdma_bc_send_reply()` and helper `rpcrdma_bc_marshal_reply()`.
- Cleanup and recycling: `xprt_rdma_bc_destroy()` and `xprt_rdma_bc_free_rqst()`.
- Receive path: `rpcrdma_bc_receive_call()` and helper `rpcrdma_bc_rqst_get()`.
- Data structures include `struct rpcrdma_xprt`, `struct rpcrdma_req`, `struct rpcrdma_rep`, `struct rpc_rqst`, the transport `bc_pa_list`, and `bc_alloc_count`.

## Control flow
- Setup records the maximum backward request credits in `rb_bc_srv_max_requests`; the implementation uses half of `RPCRDMA_BACKWARD_WRS`.
- When a callback Call arrives, `rpcrdma_bc_receive_call()` reads the XID and remaining inline payload from the reply stream, obtains a recycled or newly allocated backchannel `rpc_rqst`, points its receive buffer at the incoming RDMA receive buffer, attaches the `rpcrdma_rep` to the request, and passes the call upward.
- `rpcrdma_bc_rqst_get()` first tries the preallocated/recycled list. If empty, it creates an `rpcrdma_req` up to `RPCRDMA_BACKWARD_WRS`, initializes the send buffer, and marks the backchannel preallocation state.
- Reply sending requires an already connected transport and a congestion credit. `rpcrdma_bc_marshal_reply()` builds a minimal RPC/RDMA header, prepares send SGEs, and `xprt_rdma_bc_send_reply()` posts the send through `frwr_send()`.
- Freeing a request returns the receive buffer to the RDMA buffer pool, clears the reply pointer, puts the request back on `bc_pa_list`, and drops the transport reference.
- Destroy walks `bc_pa_list` and destroys each associated RDMA request.

## Dependencies
- SunRPC transport, service, and backchannel APIs from `xprt.h`, `svc.h`, `svc_xprt.h`, `svc_rdma.h`, and `bc_xprt.h`.
- RPC/RDMA internals from `xprt_rdma.h`, including request/reply allocation, buffer helpers, header constants, and send preparation.
- XDR stream helpers for encoding the RPC/RDMA backchannel reply header.
- FRWR send path in `frwr_ops.c`.
- Tracepoints from `trace/events/rpcrdma.h`.

## Integration points
- Compiled only when `CONFIG_SUNRPC_BACKCHANNEL` adds `backchannel.o` in the xprtrdma Makefile.
- Used by NFSv4.1-style callback traffic where the server sends reverse-direction RPC calls on a client-established RDMA connection.
- The reply path shares the main RDMA send queue and congestion accounting with forechannel RPC traffic.
- Receive buffers remain attached to `rpcrdma_req` objects until the upper layer finishes decoding and frees the backchannel request.

## Risks
- Backchannel credits are intentionally ignored at this transport level, so `RPCRDMA_BACKWARD_WRS` is the main guard against resource exhaustion.
- Incoming callback receive buffers are referenced directly by the request; premature repost or release would corrupt upper-layer decoding.
- Reply marshalling supports inline backchannel messages bounded by endpoint inline send/receive limits and `PAGE_SIZE`.
- If `frwr_send()` fails, the code closes the RDMA transport and requests reconnect; callers must be ready to retry only when appropriate.
- Request recycling manipulates `bc_pa_list` under a spinlock, but allocation occurs outside the lock; concurrent receives depend on `bc_alloc_count` limiting.

## Test/build signals
- Build should cover `CONFIG_SUNRPC_BACKCHANNEL=y` with RPC/RDMA enabled.
- Runtime checks should verify callback Calls are delivered, replies are marshalled with the expected minimal RPC/RDMA header, recycled requests return to `bc_pa_list`, and transport close occurs on send failure.
- Stress tests should exceed available recycled requests to exercise dynamic allocation and the `RPCRDMA_BACKWARD_WRS` cap.
