# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_sh_mask.h

## Purpose

This UMC 8.7.0 field-layout header defines shifts and masks for GECC counter control/count registers and MCA UMC status/address registers. It complements `umc_8_7_0_offset.h` by describing how to decode or compose the register values.

## Important APIs/Data Structures

The file exports only preprocessor constants.

- `UMCCH0_0_GeccErrCntSel` includes `GeccErrCntCsSel` in bits `3:0`, plus `GeccErrInt`, `GeccErrCntEn`, and `PoisonCntEn`.
- `UMCCH0_0_GeccErrCnt` splits correctable and uncorrectable GECC counts into low and high 16-bit fields.
- `MCA_UMC_UMC0_MCUMC_STATUST0` defines a 64-bit MCA status layout with error-code, address-LSB, error-core, scrub, poison, deferred, UECC, CECC, transparent, syndrome-valid, TCC, PCC, address-valid, misc-valid, enable, UC, overflow, and valid fields.
- `MCA_UMC_UMC0_MCUMC_ADDRT0` defines `ErrorAddr`, `LSB`, and reserved high bits.

## Control Flow

There is no executable flow. External code uses the constants to configure GECC counting by chip-select, read counters, test MCA status validity/classification bits, and reconstruct the address information from `MCUMC_ADDRT0` when the status record is valid.

## Dependencies

This header has no includes. It depends on 64-bit-safe mask handling for MCA status/address fields and on pairing with the UMC 8.7.0 offset header. Callers must implement read-modify-write and reserved-bit preservation outside this file.

## Integration Points

The `GeccErrCntCsSel` field is an important 8.7.0-specific integration point because it lets software select a chip-select-specific counter source. MCA status bits integrate with AMDGPU RAS classification for correctable, uncorrectable, poison, deferred, overflow, and valid-address reporting. The address `LSB` field can be used with `ErrorAddr` to present granularity-aware error locations.

## Risks

High-bit MCA masks require 64-bit values throughout the decode path. The chip-select selector is absent from some later headers, so shared code must be version-aware. Reserved fields are exposed as masks but should generally be preserved rather than written. Counter fields can wrap, and the header does not encode sampling cadence or overflow policy.

## Test/Build Signals

Compile tests should catch macro syntax and include-guard errors. Runtime signals include selecting GECC counters by chip-select, observing correctable/uncorrectable counter changes, decoding injected MCA records, and confirming address LSB/error-address handling on UMC 8.7.0 hardware.
