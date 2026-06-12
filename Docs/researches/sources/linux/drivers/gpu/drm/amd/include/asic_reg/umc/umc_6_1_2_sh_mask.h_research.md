# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_sh_mask.h

## Purpose

`umc_6_1_2_sh_mask.h` defines bit shifts and masks for the UMC 6.1.2 ARCT ECC error counter and MCA UMC status/address registers. It is the field companion to `umc_6_1_2_offset.h`.

The content is generated compile-time metadata. It gives UMC/RAS consumers stable names for ARCT field extraction and composition.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_1_2_SH_MASK_HEADER` and uses `_ARCT` register prefixes.

- `UMCCH0_0_EccErrCntSel_ARCT` fields define chip-select selection, error-interrupt bits, and counter enable.
- `UMCCH0_0_EccErrCnt_ARCT` exposes the 16-bit ECC error count.
- `MCA_UMC_UMC0_MCUMC_STATUST0_ARCT` fields define the 64-bit MCA status layout: error code, extended code, reserved regions, core id, scrub, poison, deferred, UECC, CECC, transparent, syndrome-valid, TCC, core-id-valid, PCC, address-valid, misc-valid, enable, uncorrected, overflow, and valid.
- `MCA_UMC_UMC0_MCUMC_ADDRT0_ARCT` fields define `ErrorAddr`, `LSB`, and reserved top bits.

The field layout mirrors the UMC 6.1.1 non-ARCT shift/mask header while preserving distinct `_ARCT` names.

## Control Flow

There is no executable control flow. Consumer flow is:

1. Access `_ARCT` registers using offsets from `umc_6_1_2_offset.h`.
2. Use these `_ARCT` field macros to select ECC counter controls and read counter values.
3. Decode MCA status validity, severity, overflow, and address-related fields.
4. Decode MCA address fields only when caller-side status checks indicate the address is valid.

## Dependencies

This header has no direct includes. It depends on the UMC 6.1.2 ARCT offset header, AMDGPU register access helpers, and RAS/error-reporting code.

The MCA field masks require 64-bit-safe operations. The `_ARCT` suffix is part of the API contract and should match the offset symbols used by the same caller.

## Integration Points

ECC counter fields integrate with ARCT UMC corrected-error counting by chip select. MCA status and address fields integrate with ARCT UMC error classification, logging, page/error address reporting, and recovery workflows.

The header also provides a stable generated interface for any code that supports both UMC 6.1.1 non-ARCT and UMC 6.1.2 ARCT variants without sharing macro names.

## Risks

The layout similarity to UMC 6.1.1 can encourage copy/paste that drops `_ARCT` suffixes or overlooks the matching offset header's base-index difference. Such mistakes can create compile errors or, if hidden behind wrappers, wrong-register accesses.

MCA validity and overflow bits must be interpreted before dependent fields are trusted. Address reconstruction depends on the 6.1.x `LSB` field in the address register and should not be mixed with the UMC 12.0.0 status-word `AddrLsb` layout.

Counter and interrupt fields may have side effects when written; reserved fields should be preserved.

## Test/Build Signals

Build signal is successful compilation of UMC 6.1.2 ARCT paths with all `_ARCT` field macros available. Runtime validation should include ECC counter selection/count reads, MCA corrected/uncorrected classification, overflow handling, and address reconstruction on matching ARCT hardware or error-injection support.
