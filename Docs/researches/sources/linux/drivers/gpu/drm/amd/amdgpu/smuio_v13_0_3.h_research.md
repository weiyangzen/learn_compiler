# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.h

## Purpose
`smuio_v13_0_3.h` exposes the SMUIO v13.0.3 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v13_0_3_funcs`.

## Control flow
The header is declaration-only.

## Dependencies
It depends on SOC15 common definitions for the function-table type.

## Integration points
ASIC setup selects this table for SMUIO v13.0.3 identity callbacks.

## Risks
Wrong version selection can read incompatible MCM config fields. The table does not include ROM access, so consumers must handle absent callbacks.

## Test/build signals
Link success and successful die/socket/package queries are the primary signals.
