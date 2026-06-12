# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_sh_mask.h

## Purpose

This header defines bit shifts and masks for the DF 1.7 registers named in the matching offset header. It lets driver code construct and decode register values without hard-coding field positions.

## Important APIs/Data Structures

- `_df_1_7_SH_MASK_HEADER` is the include guard.
- `FabricConfigAccessControl` fields include `CfgRegInstAccEn`, `CfgRegInstAccRegLock`, and `CfgRegInstID`.
- `DF_PIE_AON0_DfGlobalClkGater` exposes the `MGCGMode` field.
- `DF_CS_AON0_DramBaseAddress0` exposes address-range validity, legacy MMIO hole enablement, interleave channel count, interleave address selection, and DRAM base address fields.
- `DF_CS_AON0_CoherentSlaveModeCtrlA0` exposes the `ForceParWrRMW` bit.
- Every field is represented by a `__SHIFT` macro and a matching `_MASK` macro.

## Control Flow

There is no runtime control flow. The preprocessor exports constants after the include guard passes. Downstream code supplies the read/modify/write behavior using these constants.

## Dependencies

There are no direct includes. The header depends conceptually on `df_1_7_offset.h` because it does not define where the registers live, only how their values are laid out.

## Integration Points

The field macros are consumed by AMDGPU register manipulation helpers, manual bit extraction code, and hardware setup paths that need DF 1.7 fabric access, memory mapping, clock gating, or coherent slave behavior. It also aligns with `df_1_7_default.h` for default-value interpretation of `FabricConfigAccessControl`.

## Risks

- Field names are tied to exact register names; mixing this file with a different revision's offset header can silently produce invalid register programming.
- `DramBaseAddr_MASK` covers the high 20 bits, so callers must preserve low control bits during read/modify/write.
- `ForceParWrRMW` is a single bit in a control register; an incorrect write could alter coherent slave write behavior.

## Test/Build Signals

The file should pass preprocessing in any C translation unit. Stronger validation comes from register programming tests or boot logs on DF 1.7 hardware showing correct fabric config access, DRAM base decoding, and no unexpected clock-gating or coherent-slave warnings.
