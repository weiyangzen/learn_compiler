# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_offset.h

## Purpose

`umc_6_1_1_offset.h` defines register offsets and base indices for UMC 6.1.1 ECC error counters and MCA UMC status/address registers. It is a small generated address map used by AMDGPU UMC/RAS paths.

The header locates registers only; bit fields are defined in `umc_6_1_1_sh_mask.h`.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_1_1_OFFSET_HEADER`.

- `mmUMCCH0_0_EccErrCntSel` at `0x0360` with base index `0`.
- `mmUMCCH0_0_EccErrCnt` at `0x0361` with base index `0`.
- `mmMCA_UMC_UMC0_MCUMC_STATUST0` at `0x03c2` with base index `0`.
- `mmMCA_UMC_UMC0_MCUMC_ADDRT0` at `0x03c4` with base index `0`.

The names use the older `mm` prefix and non-ARCT suffix style, unlike the closely related UMC 6.1.2 header.

## Control Flow

There is no runtime flow in the file. Consumer flow is:

1. Include this offset header and the matching 6.1.1 shift/mask header.
2. Use `mm...` offsets plus `_BASE_IDX` values with AMDGPU register access helpers.
3. Select and read ECC counters or read MCA status/address registers.
4. Decode fields and apply RAS policy in caller code.

## Dependencies

This header has no includes. It depends on AMDGPU register-access conventions and must be used with the UMC 6.1.1 field layout.

The base index value of `0` is part of the access contract. It differs from the UMC 6.1.2 ARCT header in this group, where the equivalent names use base index `1`.

## Integration Points

The ECC counter selection/count offsets integrate with corrected-error counting and chip-select selection. The MCA status/address offsets integrate with UMC machine-check decoding, RAS logging, error severity classification, and address reporting.

Higher-level code is responsible for iterating UMC instances and mapping these generated register names to the correct hardware instance.

## Risks

Using this 6.1.1 offset header with 6.1.2 ARCT names or base-index assumptions can compile only if names are adapted, but the register aperture can be wrong. Using it with UMC 12.0.0 field names can also create incorrect ECC-counter semantics.

The header does not encode register access side effects. ECC counter selection, counter clearing, MCA status consumption, and address validity checks must be implemented by the caller.

## Test/Build Signals

Build signal is successful AMDGPU compilation for ASIC paths using UMC 6.1.1 register names. Runtime validation should exercise ECC counter selection/count reads and MCA status/address reads under RAS test injection or hardware error reporting.

Regression signs include zero or stale ECC counts, bad MCA status decoding, wrong error addresses, or failures only on ASICs that use the UMC 6.1.1 base-index convention.
