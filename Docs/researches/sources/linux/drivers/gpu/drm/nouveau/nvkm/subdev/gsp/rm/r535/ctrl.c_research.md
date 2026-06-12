# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ctrl.c

## Purpose
`ctrl.c` implements R535 RM control RPC helpers for issuing command-style requests against existing RM objects.

## Important APIs/Data Structures
`r535_gsp_rpc_rm_ctrl_get` allocates a `GSP_RM_CONTROL` RPC payload. `r535_gsp_rpc_rm_ctrl_push` submits it, optionally returns reply parameters, and maps RM status to errno. `r535_gsp_rpc_rm_ctrl_done` releases replies. `r535_ctrl` exports the API.

## Control Flow
Callers allocate parameters with object handle and command ID, fill them, then push. If a reply payload is requested, ownership of `params` remains until `done`; otherwise the RPC is completed immediately.

## Dependencies
It depends on `<rm/rpc.h>`, R535 generated control/RPC headers, and common GSP RPC status conversion.

## Integration Points
Display, FIFO, device event, graphics, FBSR, and BAR code use control commands for configuration queries and state changes.

## Risks
The ownership model differs based on `repc`; forgetting `done` leaks replies, while using parameters after `done` is invalid. Command IDs and payload sizes must match generated RM definitions.

## Test/Build Signals
Runtime signal is successful RM control reads/writes and no unexpected `ctrl cmd` failure logs.
