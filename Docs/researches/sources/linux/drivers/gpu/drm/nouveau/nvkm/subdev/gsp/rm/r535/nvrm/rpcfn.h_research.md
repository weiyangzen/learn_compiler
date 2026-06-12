# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/rpcfn.h

## Purpose
Defines r535 GSP/RM/UVM RPC function IDs used on the command queue.

## Important APIs/data structures
The generated enum maps `NV_VGPU_MSG_FUNCTION_*` values for allocation, free, control, static info, registry, system info, BAR/VMM operations, context promotion, display, FIFO, UVM, suspend/hibernation, and continuation records.

## Control flow
The header has no executable flow. RPC senders place these IDs in the RPC header; the transport and firmware use them to route requests and replies. Large RPCs use `CONTINUATION_RECORD` for subsequent chunks.

## Dependencies
Depends on `nvrm/nvtypes.h`. Payload definitions come from the command-specific headers in this directory.

## Integration points
`gsp.c` uses IDs such as `GET_GSP_STATIC_INFO`, `GSP_SET_SYSTEM_INFO`, `SET_REGISTRY`, and `UNLOADING_GUEST_DRIVER`. `rpc.c` uses `CONTINUATION_RECORD` for split messages and all callers use these constants through RM helper APIs.

## Risks
Function IDs are strict firmware ABI. A numbering mismatch can send a valid payload to the wrong RM handler. Large-message continuation depends on the specific continuation ID.

## Test/build signals
Build signal is successful RPC helper and caller compilation. Runtime signals include successful boot RPCs, allocation/control RPCs, and correct handling of large payloads.
