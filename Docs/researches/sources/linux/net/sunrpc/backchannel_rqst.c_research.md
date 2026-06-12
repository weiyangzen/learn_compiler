# Research: sources/linux/net/sunrpc/backchannel_rqst.c

## Purpose
This file manages preallocated RPC request structures and XDR buffers for SunRPC backchannel callback traffic. It supports setup, teardown, lookup, completion, enqueue, and reuse of backchannel `rpc_rqst` objects attached to an RPC transport.

## Important APIs/Data Structures
- `BC_MAX_SLOTS` caps backchannel slots at 64.
- Exported entry points include `xprt_svc_destroy_nullify_bc()`, `xprt_setup_backchannel()`, `xprt_destroy_backchannel()`, and `xprt_enqueue_bc_request()`.
- Transport-operation entry points include `xprt_setup_bc()`, `xprt_destroy_bc()`, `xprt_free_bc_rqst()`, and `xprt_lookup_bc_request()`.
- Each preallocation is a `struct rpc_rqst` with preallocated receive and send `struct xdr_buf` head pages and list state in `rq_bc_pa_list`.
- `RPC_BC_PA_IN_USE`, `bc_pa_lock`, `bc_pa_list`, `bc_alloc_count`, `bc_alloc_max`, and `bc_slot_count` coordinate ownership and capacity.

## Control Flow
- `xprt_setup_backchannel()` delegates to the transport `bc_setup` op; generic setup is implemented by `xprt_setup_bc()`.
- `xprt_setup_bc()` allocates requested request/buffer pairs into a temporary list, then splices them into the transport preallocation list under lock.
- Incoming callbacks call `xprt_lookup_bc_request()` to find a matching XID allocation or acquire a free one, optionally allocating one on demand up to the slot cap.
- `xprt_complete_bc_request()` removes the request from the preallocation list, marks it in use, records copied bytes, and enqueues it to the backchannel service.
- `xprt_free_bc_rqst()` clears in-use state, reinitializes buffers, and returns the request to the preallocation list if capacity still exists; otherwise it frees it.
- `xprt_destroy_bc()` removes up to a caller-specified number of idle preallocations.

## Dependencies
- Depends on SunRPC transport and backchannel types from `<linux/sunrpc/xprt.h>` and `<linux/sunrpc/bc_xprt.h>`.
- Uses service-side callback queueing through `svc_serv`, `lwq_enqueue()`, and `svc_pool_wake_idle_thread()`.
- Relies on transport ops for protocol-specific backchannel setup, destroy, request lookup, and free behavior.

## Integration Points
- NFSv4.1 callback channels and RPC-over-RDMA backchannel receive paths use these helpers to turn inbound callback records into service work.
- The client task path in `clnt.c` uses backchannel tasks to send replies for these service-side callbacks.
- `xprt_svc_destroy_nullify_bc()` synchronizes service destruction with callback receive paths using `bc_pa_lock`.

## Risks
- Slot accounting touches both list counts and atomics; mismatches can leak slots, exceed `BC_MAX_SLOTS`, or free active requests.
- `xprt_enqueue_bc_request()` takes an xprt reference before checking `bc_serv`; if no service is present, callers depend on later request cleanup to balance references.
- Buffer reinitialization assumes one-page head buffers allocated by this file; transport-specific changes to buffer shape must keep this compatible.
- Locking differs between softirq and process contexts (`spin_lock` versus `spin_lock_bh`), so new callers must preserve context assumptions.

## Test/Build Signals
- Build coverage requires `CONFIG_SUNRPC_BACKCHANNEL` users and transport ops that reference generic backchannel helpers.
- Runtime tests should exercise session setup/teardown, callback receive, reply send, dynamic allocation under load, and session removal while requests are in use.
- Useful diagnostics include slot counts, preallocation list emptiness, and warnings on freeing requests still marked in use.
