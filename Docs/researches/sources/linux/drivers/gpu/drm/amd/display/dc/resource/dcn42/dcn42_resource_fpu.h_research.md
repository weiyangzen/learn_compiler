# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.h

## Purpose
This header declares the DCN42 FPU-side resource helper used by the non-FPU resource implementation when deciding z-state support.

## Important APIs/Data Structures
- `dcn42_decide_zstate_support(struct dc *dc, struct dc_state *context)` is the sole public declaration.
- The header includes `core_types.h` for `struct dc` and `struct dc_state`.

## Control Flow
The header has no executable control flow. It provides the declaration consumed by `dcn42_resource.c` and implemented in `dcn42_resource_fpu.c`.

## Dependencies
The header depends only on `core_types.h`. Callers must execute the implementation within the display core's floating-point guard because the implementation asserts FP availability and reads DML bandwidth values.

## Integration Points
`dcn42_resource.c` includes this header and calls the declared function during programming-mode bandwidth validation. The declaration separates FPU-sensitive policy from the main resource file.

## Risks
Any signature drift between header and implementation will break compilation. Because the helper is FPU-sensitive, calling it outside `DC_FP_START/END` would violate the implementation's assertion.

## Test/Build Signals
Successful compilation of `dcn42_resource.c` and `dcn42_resource_fpu.c` is the primary signal. Runtime validation should confirm calls occur only under the DC FPU guard.
