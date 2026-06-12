# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_sh_mask.h

## Purpose

This header defines DF 3.6 field shifts and masks for fabric configuration, clock gating, global interleave control, DRAM base/limit decoding, and hardware assert masking. It is the bit-layout companion to the DF 3.6 offset header.

## Important APIs/Data Structures

- `_df_3_6_SH_MASK_HEADER` is the include guard.
- `FabricConfigAccessControl` fields cover config-instance access enable, register lock, and instance ID.
- `DF_PIE_AON0_DfGlobalClkGater__MGCGMode_*` defines the global clock-gating mode field.
- `DF_CS_UMC_AON0_DfGlobalCtrl__GlbHashIntlvCtl64K/2M/1G_*` defines hash interleave controls by page-size region.
- `DF_CS_UMC_AON0_DramBaseAddress0_*` defines range validity, legacy MMIO hole, interleave channel count/address selection, and DRAM base address. It includes an `ALDEBARAN_...IntLvNumChan_MASK` variant.
- `DF_CS_UMC_AON0_DramLimitAddress0_*` defines destination fabric ID, IO request allowance, and DRAM limit address fields.
- `DF_CS_UMC_AON0_HardwareAssertMaskLow__HWAssertMsk0..31_*` and `DF_NCS_PG0_HardwareAssertMaskHigh__HWAssertMsk0..31_*` expose one mask bit per hardware assert line.

## Control Flow

The header contains no runtime logic. It provides constants used by callers in read/modify/write sequences, field extraction, and value construction.

## Dependencies

There are no direct includes. Correct use depends on pairing these bit fields with DF 3.6 offsets and accessors, especially because the same broad hardware concepts appear in DF 1.7 and DF 4.x headers with different names, offsets, or base indices.

## Integration Points

The macros integrate with AMDGPU DF memory topology parsing, interleave setup, fabric config access, clock-gating configuration, and error/assert masking. The Aldebaran-specific interleave mask is an integration point for ASIC-specific conditionals that need a wider `IntLvNumChan` encoding.

## Risks

- The `ALDEBARAN_...IntLvNumChan_MASK` variant means generic code must select the right mask for the ASIC, not just the base DF 3.6 name.
- Hardware assert masks are individually enumerated for 64 total bits across low/high registers; off-by-one errors in generated or manual loops can mask the wrong assert.
- DRAM base and limit address masks occupy high bits, while low bits carry control/routing metadata. Whole-register writes can corrupt unrelated fields.
- Field names use both block comments and line comments, but the macros themselves are the authoritative interface.

## Test/Build Signals

Compilation confirms macros are available. Higher-value validation is a boot or driver-init path on DF 3.6 hardware that decodes DRAM ranges correctly, programs hash interleave controls as expected, handles hardware assert masks without register faults, and exercises Aldebaran-specific interleave handling when applicable.
