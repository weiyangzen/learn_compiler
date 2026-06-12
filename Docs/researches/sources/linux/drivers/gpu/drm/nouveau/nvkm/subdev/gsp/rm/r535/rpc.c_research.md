# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rpc.c

## Purpose
Implements r535 GSP command/status queue transport for synchronous RPCs, split large RPCs, asynchronous message dispatch, and reply lifetime management.

## Important APIs/data structures
Exports `r535_rpc` as `struct nvkm_rm_api_rpc` with `.get`, `.push`, and `.done`. Internal structures mirror queue element and RPC headers: `r535_gsp_msg`, `nvfw_gsp_rpc`, and `r535_gsp_msg_info`. Also exports `r535_rpc_status_to_errno()`, `r535_gsp_msg_recv()`, `r535_gsp_msg_ntfy_add()`, and `r535_gsp_rpc_poll()`.

## Control flow
Callers allocate payloads through `r535_gsp_rpc_get()`, which builds an RPC header inside a command queue message. `r535_gsp_rpc_push()` serializes access with `cmdq.mutex`, splits oversized payloads into initial and `CONTINUATION_RECORD` RPCs, pushes queue entries, and waits according to the reply policy. Receive-side code peeks queue entries, allocates enough memory, copies wrapped entries including continuation chunks, dispatches asynchronous notifications, and advances read pointers.

## Dependencies
Depends on `<rm/rpc.h>`, `nvrm/rpcfn.h`, GSP queue memory initialized in `gsp.c`, falcon doorbells, Linux `kvmalloc`, and Nouveau logging/debug helpers.

## Integration points
All RM allocation/control/static-info/system-info/registry paths use this transport through the RM API. `gsp.c` registers message notifications consumed by `r535_gsp_msg_recv()`.

## Risks
Queue pointer arithmetic, checksum generation, continuation sizing, and memory barriers are correctness-critical. Timeouts use busy micro-sleeps. Any mismatch with firmware header layout or max message size can deadlock boot or drop replies.

## Test/build signals
Build signal is successful RM RPC API linkage. Runtime signals include `GSP_INIT_DONE` polling, successful request/reply RPCs, correct async event handling, and no timeout or continuation-record errors.
