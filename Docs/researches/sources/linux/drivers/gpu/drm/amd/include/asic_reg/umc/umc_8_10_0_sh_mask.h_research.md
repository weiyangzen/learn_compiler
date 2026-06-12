# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_10_0_sh_mask.h

## Purpose

This UMC 8.10.0 field-layout header defines shift and mask macros for the registers named in `umc_8_10_0_offset.h`. It lets AMDGPU RAS and memory-controller code pack or extract GECC counter controls, GECC counter values, MCA status bits, MCA error addresses, and uncorrectable-error fatal-control state.

## Important APIs/Data Structures

The exported interface is a set of `__SHIFT` and `_MASK` preprocessor macros.

- `UMCCH0_0_GeccErrCntSel` fields cover GECC interrupt selection, GECC counter enable, and poison counter enable.
- `UMCCH0_0_GeccErrCnt` splits the low 16 bits as `GeccErrCnt` and the high 16 bits as `GeccUnCorrErrCnt`.
- `MCA_UMC_UMC0_MCUMC_STATUST0` is a 64-bit MCA status layout with error code, extended code, address LSB, core ID, scrub, poison, deferred, UECC, CECC, transparent, syndrome-valid, TCC, error-core-ID-valid, PCC, address-valid, misc-valid, enabled, uncorrected, overflow, and valid flags.
- `MCA_UMC_UMC0_MCUMC_ADDRT0` exposes the 56-bit `ErrorAddr` field.
- `UMCCH0_0_GeccCtrl` exposes `UCFatalEn` at bit 13.

## Control Flow

There is no runtime control flow in this file. Consumers read a register, mask and shift fields from the value, or compose a value before writing a register. A typical external flow is to enable counting through `GeccErrCntSel`, read `GeccErrCnt`, check `MCUMC_STATUST0.Val` and related error-class flags, and decode `MCUMC_ADDRT0.ErrorAddr` when `AddrV` is set.

## Dependencies

The file has no includes and defines no types. It depends on callers using integer widths suitable for 64-bit MCA masks and pairing these fields with `umc_8_10_0_offset.h`. It also depends on AMDGPU register helpers preserving reserved bits during read-modify-write sequences.

## Integration Points

RAS reporting can use the CECC/UECC/UC/Overflow/Val bits to classify memory errors. Address decode paths can combine `AddrLsb`, `AddrV`, and `ErrorAddr`. Poison and deferred bits integrate with error containment policy, while `UCFatalEn` integrates with platform decisions about whether uncorrectable UMC errors should become fatal.

## Risks

Several masks are 64-bit constants; truncating them through 32-bit temporaries would silently lose high MCA status bits such as `Val`, `UC`, and `Overflow`. Reserved fields are named but should not be treated as writable policy bits. GECC control and count fields share similar names across UMC generations, so using the wrong prefix or generation can misread counters or control the wrong behavior.

## Test/Build Signals

Build coverage should catch malformed macros and missing include guards. Runtime validation is hardware-facing: GECC counter enable/read tests, MCA status decode tests using injected or logged errors, address-valid/error-address reporting, and fatal-unrecoverable-error policy checks on UMC 8.10.0 systems.
