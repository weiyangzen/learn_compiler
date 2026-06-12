# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ctrl.h

## Purpose
Defines the generic r535 GSP-RM control RPC envelope.

## Important APIs/data structures
`rpc_gsp_rm_control_v03_00` contains client handle, object handle, control command, status, parameter size, flags, and flexible `params[]` payload.

## Control flow
This header is declarative. RM control helpers allocate the envelope, append command-specific parameters, send the control RPC, and inspect the returned status and params.

## Dependencies
Depends on `nvrm/nvtypes.h`; command IDs and parameter structs are supplied by the other `nvrm/*.h` headers.

## Integration points
All listed C files that call `nvkm_gsp_rm_ctrl_get()`, `_rd()`, `_wr()`, `_push()`, and `_done()` ultimately use this envelope for RM control commands.

## Risks
Incorrect `paramsSize` or command-specific structure layout can corrupt replies or cause firmware rejection. Callers must pair `_push()` replies with `_done()` to avoid leaks.

## Test/build signals
Build signal is control helper compilation. Runtime signals are successful RM control reads/writes for display, FIFO, GR, VMM, FBSR, and GSP static-info paths.
