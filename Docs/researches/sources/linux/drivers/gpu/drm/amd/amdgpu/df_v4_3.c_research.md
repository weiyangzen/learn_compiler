# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v4_3.c

## Purpose
Implements the DF 4.3 RAS poison-mode query callback. It reads DF hardware assert mask registers and reports whether poison handling is consistently enabled.

## Important APIs/Data Structures
- `df_v4_3_funcs` is the exported `struct amdgpu_df_funcs` table with `.query_ras_poison_mode` populated.
- `df_v4_3_query_ras_poison_mode()` reads low/high hardware assert mask registers and extracts `HWAssertMsk0`, `HWAssertMsk1`, `HWAssertMsk28`, and `HWAssertMsk31`.

## Control Flow
The callback reads `regDF_CS_UMC_AON0_HardwareAssertMaskLow` and `regDF_NCS_PG0_HardwareAssertMaskHigh`. It extracts four fields. If all four are set, it returns true. If all four are clear, it returns false. For any mixed state, it warns with the four observed values and returns false.

## Dependencies
- AMDGPU device state from `amdgpu.h` for `adev` and `adev->dev`.
- Generated DF 4.3 offset and mask headers for register names and field extraction metadata.
- SOC15 register helper `RREG32_SOC15` and field helper `REG_GET_FIELD`.
- Kernel device warning helper `dev_warn`.

## Integration Points
- ASIC discovery/setup installs `df_v4_3_funcs` for DF 4.3 hardware.
- RAS code can call `adev->df.funcs->query_ras_poison_mode` to decide whether poison mode is enabled.

## Risks
- Mixed mask state is treated as disabled, which is conservative but can hide partial hardware programming behind a warning.
- The callback assumes the four selected assert mask fields are the complete signal for poison-mode consistency on DF 4.3.
- Register names use the `reg*` naming style from DF 4.3 generated headers; using older `mm*` names would not compile.

## Test/Build Signals
- Build signals include successful resolution of DF 4.3 generated register and mask names.
- Runtime RAS validation should cover all mask fields set, all clear, and mixed states with warning emission.
- Hardware register readback is the primary signal because this file has no software state.
