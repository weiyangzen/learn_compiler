# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_1_sh_mask.h

## Purpose

`umc_6_1_1_sh_mask.h` defines bit shifts and masks for UMC 6.1.1 ECC error counter selection/count registers and MCA UMC status/address registers. It is the field-layout companion to `umc_6_1_1_offset.h`.

The header exists so UMC/RAS code can decode error counter and machine-check data through symbolic constants.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_1_1_SH_MASK_HEADER`.

- `UMCCH0_0_EccErrCntSel` fields include chip-select selection (`EccErrCntCsSel`), error interrupt status/selection (`EccErrInt`), and counter enable (`EccErrCntEn`).
- `UMCCH0_0_EccErrCnt` exposes the 16-bit `EccErrCnt` field.
- `MCA_UMC_UMC0_MCUMC_STATUST0` fields include error code, extended error code, core id, scrub, poison, deferred, UECC, CECC, transparent, syndrome-valid, TCC, core-id-valid, PCC, address-valid, misc-valid, enable, uncorrected, overflow, and valid bits, with reserved regions explicitly named.
- `MCA_UMC_UMC0_MCUMC_ADDRT0` exposes a 56-bit `ErrorAddr`, an `LSB` field at bits 56 through 61, and reserved top bits.

## Control Flow

There is no executable flow. Consumer flow is:

1. Program or read `mmUMCCH0_0_EccErrCntSel` to choose and enable ECC error counting.
2. Read `mmUMCCH0_0_EccErrCnt` and extract the counter field.
3. Read MCA status and test validity/severity bits such as `Val`, `Overflow`, `UC`, `CECC`, and `UECC`.
4. If address-valid state permits, read MCA address and combine `ErrorAddr` with `LSB` according to caller-side address reconstruction logic.

## Dependencies

The header has no includes. It depends on the UMC 6.1.1 offset names and on AMDGPU register access, RAS classification, and memory-error reporting code.

The MCA masks are 64-bit values; consumers must operate on 64-bit register values rather than truncating them to 32 bits.

## Integration Points

ECC counter fields integrate with corrected-error monitoring by chip select. MCA status fields integrate with machine-check and RAS paths that decide whether an event is corrected, uncorrected, deferred, scrub-related, poisoned, overflowed, or address-bearing.

The address fields integrate with error-address logging and any higher-level bad-page or retirement logic available for the device.

## Risks

MCA validity bits must gate interpretation of dependent fields. Reading or reporting address data without checking `AddrV` can produce misleading diagnostics.

The `LSB` field is part of the UMC 6.1.1 address register layout; UMC 12.0.0 moves comparable low-address information into the status word. Mixing layouts can corrupt error address reconstruction.

Counter enable/selection and interrupt fields may have hardware side effects. Callers should preserve reserved fields and avoid treating this header as a sequencing specification.

## Test/Build Signals

Build signal is successful compilation of UMC 6.1.1 RAS code with all referenced field macros defined. Runtime validation should cover counter enable/select/count reads, corrected and uncorrected ECC classification, overflow handling, and address reconstruction on matching hardware or RAS injection paths.
