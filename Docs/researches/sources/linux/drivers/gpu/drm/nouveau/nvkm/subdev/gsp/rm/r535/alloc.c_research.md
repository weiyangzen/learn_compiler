# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/alloc.c

## Purpose
`alloc.c` implements R535 RM object allocation and free RPC helpers used by higher-level GSP-RM objects.

## Important APIs/Data Structures
`r535_gsp_rpc_rm_alloc_get` prepares an `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC` RPC and returns the parameter payload. `r535_gsp_rpc_rm_alloc_push` submits it and converts RM status to errno. `r535_gsp_rpc_rm_alloc_done` releases an RPC reply. `r535_gsp_rpc_rm_free` sends an RM free RPC. `r535_alloc` exposes these callbacks as `nvkm_rm_api_alloc`.

## Control Flow
Allocation callers request a payload, fill class-specific parameters, then push the RPC. Free sends root/client/old-object handles and waits for a reply. Status codes other than retry/busy are logged as errors.

## Dependencies
It depends on `<rm/rpc.h>`, R535 generated allocation/RPC function headers, common GSP RPC helpers, and `r535_rpc_status_to_errno`.

## Integration Points
Almost every R535 RM object constructor uses this file through `nvkm_gsp_rm_alloc_get`, `nvkm_gsp_rm_alloc_wr`, and `nvkm_gsp_rm_free`.

## Risks
Handle parent/client/object values must be correct or RM object hierarchy creation fails. Failure to call `done` for retained replies leaks RPC resources.

## Test/Build Signals
Runtime signal is successful RM allocation/free for client, device, display, FIFO, and engine objects without RM_ALLOC error logs.
