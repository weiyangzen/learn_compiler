# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_sh_mask.h

## Purpose

`umc_12_0_0_sh_mask.h` defines bit shifts and masks for the UMC 12.0.0 OD ECC counter and MCA status/address registers. It is the field-layout companion to `umc_12_0_0_offset.h`.

The file provides compile-time constants only. It lets AMDGPU code decode and compose UMC error-reporting register fields without hard-coded bit arithmetic.

## Important APIs/Data Structures

The public API is the header guard `_umc_12_0_0_SH_MASK_HEADER` plus macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

- `UMCCH0_OdEccCntSel` fields select the OD ECC counter source and expose OD ECC error interrupt bits.
- `UMCCH0_OdEccErrCnt` fields expose the 16-bit count, counter-overflow state, and overflow-clear bit.
- `MCA_UMC_UMC0_MCUMC_STATUST0` fields cover MCA error code, extended error code, address least-significant bits, core id, scrub, poison, deferred, uncorrected ECC, corrected ECC, transparent, syndrome-valid, TCC, core-id-valid, PCC, address-valid, misc-valid, enabled, uncorrected, overflow, and valid bits.
- `MCA_UMC_UMC0_MCUMC_ADDRT0` fields cover the 56-bit error address and high reserved bits.

Notable UMC 12.0.0 difference: the status register includes `AddrLsb` in the status word, while older 6.1.x headers in this group expose an `LSB` field in the address register instead.

## Control Flow

There is no executable flow. Consumer flow is:

1. Read `regUMCCH0_OdEccCntSel`, `regUMCCH0_OdEccErrCnt`, `regMCA_UMC_UMC0_MCUMC_STATUST0`, or `regMCA_UMC_UMC0_MCUMC_ADDRT0` through AMDGPU register helpers.
2. Apply this header's masks and shifts to select fields.
3. Classify the error with status bits such as `Val`, `UC`, `CECC`, `UECC`, `Overflow`, and `AddrV`.
4. Combine decoded status and address information in caller-side RAS logic.

Any acknowledgement, clearing, overflow reset, or counter-selection sequence is outside the header.

## Dependencies

This header has no direct includes. It depends on matching UMC 12.0.0 offset macros and on AMDGPU's register access and RAS machinery.

The 64-bit MCA masks use `L`-suffixed constants and assume consumers handle them with a type wide enough for 64-bit MCA register values. The field layout is UMC 12.0.0-specific.

## Integration Points

OD ECC counter fields integrate with memory error counter collection. MCA status fields integrate with RAS error classification, interrupt/service paths, logging, and recovery decisions. MCA address fields integrate with error address reporting and page retirement or bad-page handling where supported by the broader driver.

The header is also an integration contract between generated register metadata and hand-written UMC/RAS code: macro names are the stable link used by the compiler.

## Risks

Version mismatches are the primary risk. UMC 12.0.0 has field names and address/status layout differences from UMC 6.x headers, and a wrong pairing can silently decode bad status.

Counter overflow and clear bits can have side effects if written incorrectly. MCA validity bits must be checked before trusting related fields such as address, misc, syndrome, or core id. Reserved fields should be preserved on writes.

Because these are generated constants, hand modification can break synchronization with hardware definitions and companion offset files.

## Test/Build Signals

Build signal is successful AMDGPU compilation with no undefined UMC 12.0.0 field macros. Runtime signals include correct OD ECC counter values, correct detection of corrected versus uncorrected ECC states, valid MCA address reporting, and stable handling of overflow and valid bits during injected or naturally occurring memory errors.
