# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/msgfn.h

## Purpose
Defines r535 asynchronous GSP message/event function IDs.

## Important APIs/data structures
The generated enum maps `NV_VGPU_MSG_EVENT_*` names from `FIRST_EVENT` through `NUM_EVENTS`, including `GSP_INIT_DONE`, `GSP_RUN_CPU_SEQUENCER`, `POST_EVENT`, `RC_TRIGGERED`, `MMU_FAULT_QUEUED`, `OS_ERROR_LOG`, `UCODE_LIBOS_PRINT`, and ignored/drop events.

## Control flow
No executable flow is present. Message queue dispatch compares incoming RPC `function` values to these constants and invokes registered callbacks.

## Dependencies
Depends on `nvrm/nvtypes.h`. Event payload structures are defined in other headers such as `event.h`, `fifo.h`, and `gsp.h`.

## Integration points
`gsp.c` registers handlers with `r535_gsp_msg_ntfy_add()` using these IDs. `rpc.c` dispatches received asynchronous messages to the notification table.

## Risks
The enum ordering is firmware ABI. Any mismatch dispatches messages to the wrong handler, which is especially risky for CPU sequencer, event, and RC fault paths.

## Test/build signals
Build signal is successful registration of handlers. Runtime signals include receipt of `GSP_INIT_DONE`, useful OS error logs, handled RM events, and no unexpected message dumps for known event IDs.
