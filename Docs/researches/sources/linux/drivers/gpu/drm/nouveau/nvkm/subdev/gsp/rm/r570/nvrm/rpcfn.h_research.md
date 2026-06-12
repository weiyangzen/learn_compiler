# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/rpcfn.h

## Purpose
Lists R570 GSP RPC function identifiers used by Nouveau to request RM services over the firmware command queue.

## Important APIs/Data Structures
Defines an enum of `NV_VGPU_MSG_FUNCTION_*` values, including functions used in this subset such as `GET_GSP_STATIC_INFO` and `GSP_SET_SYSTEM_INFO` plus other RM control, allocation, and management RPCs.

## Control Flow
Callers pass these function IDs to `nvkm_gsp_rpc_get`, `nvkm_gsp_rpc_rd`, or related helpers, then write or read the ABI payload described by the corresponding `nvrm/*.h` header.

## Dependencies
Depends on `nvrm/nvtypes.h` and shared GSP RPC transport definitions.

## Integration Points
Central enum for R570 RM API implementations and shared RM code that sends typed control/allocation requests.

## Risks
Function IDs are protocol selectors; using an R535 value against R570 or vice versa can make a well-formed payload target the wrong firmware handler. Missing IDs block feature enablement.

## Test/Build Signals
Build signals are successful references from R570 code. Runtime signals are RPC replies with success statuses and no timeout/status translation from `r535_rpc_status_to_errno`.
