# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v1_7.c

## Purpose
Implements Data Fabric 1.7 callbacks for AMDGPU. The file provides software initialization, broadcast-mode control, framebuffer-to-HBM channel decoding, medium-grain clock gating control, clock-gating state reporting, and ECC force parity write RMW programming through `amdgpu_df_funcs`.

## Important APIs/Data Structures
- `df_v1_7_funcs` is the exported `struct amdgpu_df_funcs` table installed for DF 1.7 hardware.
- `df_v1_7_channel_number[]` maps encoded interleave channel counts to usable HBM channel counts.
- `df_v1_7_sw_init()` clears the `adev->df.hash_status` flags because this generation does not query hash interleave state here.
- `df_v1_7_enable_broadcast_mode()` toggles `mmFabricConfigAccessControl` between broadcast access and default instance access.
- `df_v1_7_update_medium_grain_clock_gating()` programs `mmDF_PIE_AON0_DfGlobalClkGater` using enum values from `df_v1_7.h`.
- `df_v1_7_enable_ecc_force_par_wr_rmw()` writes the `ForceParWrRMW` field in `DF_CS_AON0_CoherentSlaveModeCtrlA0`.

## Control Flow
The AMDGPU DF wrapper calls `.sw_init` to reset hash-status booleans. Channel queries read `mmDF_CS_AON0_DramBaseAddress0`, isolate `IntLvNumChan`, shift it into an index, and translate it through `df_v1_7_channel_number[]` after clamping out-of-range indexes to zero.

Clock-gating updates first enter DF broadcast mode through the same function table, then either set `DF_V1_7_MGCG_ENABLE_15_CYCLE_DELAY` when requested and supported by `AMD_CG_SUPPORT_DF_MGCG`, or set `DF_V1_7_MGCG_DISABLE`. The function exits broadcast mode before returning. State reporting reads the same clock-gater register and ORs `AMD_CG_SUPPORT_DF_MGCG` into the caller-provided flags when the enable value is observed.

## Dependencies
- Core AMDGPU device state from `amdgpu.h`, especially `adev->df`, `adev->df.funcs`, and `adev->cg_flags`.
- DF 1.7 generated register headers provide default values, offsets, masks, and shifts.
- SOC15 register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_FIELD15`.
- Enum values from `df_v1_7.h` define the MGCG mode encodings.

## Integration Points
- The exported `df_v1_7_funcs` table is selected by ASIC/discovery code for hardware with DF 1.7.
- Clock-gating paths call `.update_medium_grain_clock_gating` and `.get_clockgating_state`.
- Memory topology code can call `.get_fb_channel_number` and `.get_hbm_channel_number` through `adev->df.funcs`.
- ECC/RAS-related setup can call `.enable_ecc_force_par_wr_rmw`.

## Risks
- Broadcast mode changes affect DF register access globally for the duration of the update; missing the exit path would leave future register accesses in the wrong mode.
- The channel table intentionally maps several encoded values to zero; consumers must distinguish zero as unsupported/unknown rather than a real channel count.
- `get_clockgating_state` tests the enable value as a bit pattern, not by field extraction, so enum or mask changes would need careful review.
- ECC force parity RMW writes a low-level data-fabric field and can change memory error-handling semantics.

## Test/Build Signals
- Build signals include successful compilation against generated `df_1_7_*` register headers and `struct amdgpu_df_funcs` field names.
- Runtime signals include correct DF MGCG flags in clock-gating state queries, expected HBM channel counts for known interleave encodings, and no persistent broadcast-mode side effects.
- ECC validation should include register readback or RAS behavior checks when `.enable_ecc_force_par_wr_rmw` is used.
