# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v1_7.h

## Purpose
Declares the DF 1.7 public function table and the medium-grain clock-gating mode encodings used by the DF 1.7 implementation.

## Important APIs/Data Structures
- `enum DF_V1_7_MGCG` defines disable and several enable delay encodings, including the implementation-used `DF_V1_7_MGCG_ENABLE_15_CYCLE_DELAY`.
- `df_v1_7_funcs` is the exported `struct amdgpu_df_funcs` callback table.
- The header includes `soc15_common.h` for SOC15-facing AMDGPU declarations and helper context.

## Control Flow
The header has no runtime flow. Source files include it to compile register-programming code against the MGCG enum and to reference `df_v1_7_funcs`.

## Dependencies
- Depends on AMDGPU/SOC15 definitions for `struct amdgpu_df_funcs`.
- Implemented by `df_v1_7.c`.

## Integration Points
- ASIC discovery/setup code includes this header to assign `adev->df.funcs = &df_v1_7_funcs`.
- The implementation uses the enum values when writing the DF global clock-gater register.

## Risks
- Changing enum numeric values changes hardware register programming semantics.
- Removing the `soc15_common.h` include may expose missing forward declarations in consumers.
- Header/API drift against `df_v1_7.c` or `struct amdgpu_df_funcs` produces compile or link failures.

## Test/Build Signals
- Compile success confirms enum names and `df_v1_7_funcs` declaration match consumers.
- Runtime clock-gating readback should show the expected MGCG mode after enable/disable paths use these enum values.
