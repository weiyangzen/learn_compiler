# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_offset.h

## Purpose

`umc_12_0_0_offset.h` defines register offsets and base indices for a small UMC 12.0.0 register subset used by AMDGPU memory-controller error handling. It exposes symbolic register locations for OD ECC counters and MCA UMC status/address registers.

The header is data-only. It locates registers; it does not define field meanings, access sequencing, or error-handling policy.

## Important APIs/Data Structures

The public API is the guarded macro set under `_umc_12_0_0_OFFSET_HEADER`.

- `regUMCCH0_OdEccCntSel` at `0x032c` and `regUMCCH0_OdEccCntSel_BASE_IDX` set to `0`.
- `regUMCCH0_OdEccErrCnt` at `0x032d` and `regUMCCH0_OdEccErrCnt_BASE_IDX` set to `0`.
- `regMCA_UMC_UMC0_MCUMC_STATUST0` at `0x03c2` and its base index set to `0`.
- `regMCA_UMC_UMC0_MCUMC_ADDRT0` at `0x03c4` and its base index set to `0`.

The `reg` prefix distinguishes this generated naming style from older UMC headers that use `mm` prefixes.

## Control Flow

There is no runtime control flow. Consumer flow is:

1. ASIC-specific AMDGPU code includes this offset header and the matching UMC 12.0.0 shift/mask header.
2. Register access code uses the `reg...` offset macro and `_BASE_IDX` to address the UMC register aperture.
3. Field extraction and composition are performed with the companion shift/mask macros.
4. Error-counter selection, counter reads, MCA status reads, and MCA address reads are sequenced by UMC/RAS code outside this file.

## Dependencies

This header has no includes, types, or functions. It depends on AMDGPU register-access conventions where an offset macro and a `_BASE_IDX` macro together identify the target register location.

It is intended to be paired with `umc_12_0_0_sh_mask.h`; using it with another UMC version's masks can decode the wrong bits.

## Integration Points

The OD ECC counter registers integrate with code that selects and reads on-die ECC error counters. The MCA status and address registers integrate with RAS and machine-check reporting paths that classify UMC errors, test valid/overflow/uncorrected/corrected status bits, and read the associated error address.

Because this file only covers channel-zero-style symbolic registers, higher-level code is responsible for any channel, instance, or memory-controller enumeration around these base offsets.

## Risks

An incorrect offset or base index can send UMC error-handling code to the wrong hardware register while still compiling successfully. The small set of names also makes version drift easy to miss: UMC 12.0.0 uses `OdEcc...` names, while older UMC versions in this group use `EccErr...` names.

The header does not describe access side effects. Counter clear/overflow handling and MCA status consumption must follow the hardware-defined sequence implemented in caller code.

## Test/Build Signals

Build signal is successful compilation of AMDGPU code that includes UMC 12.0.0 register headers and references the `reg...` symbols. Runtime validation should check OD ECC counter selection/count reads and MCA status/address decoding on hardware that reports UMC 12.0.0 registers.

Regression symptoms are usually RAS-facing: missing ECC counts, incorrect MCA validity or overflow state, wrong error addresses, or failed register reads during memory-error handling.
