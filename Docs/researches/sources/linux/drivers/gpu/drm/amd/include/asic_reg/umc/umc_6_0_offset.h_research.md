# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_offset.h

## Purpose

`umc_6_0_offset.h` defines UMC 6.0 register offsets and base indices for four memory-controller channels. It covers ECC control, UMC configuration, and local capability registers for `UMCCH0_0` through `UMCCH3_0`.

The header is data-only and provides register locations, not field meanings or access sequencing.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_0_OFFSET_H_`.

- ECC control offsets: `mmUMCCH0_0_EccCtrl` at `0x0053`, `mmUMCCH1_0_EccCtrl` at `0x0853`, `mmUMCCH2_0_EccCtrl` at `0x1053`, and `mmUMCCH3_0_EccCtrl` at `0x1853`.
- UMC configuration offsets: `mmUMCCH0_0_UMC_CONFIG` at `0x0040`, then channel offsets at `0x0840`, `0x1040`, and `0x1840`.
- Local capability offsets: `mmUMCCH0_0_UmcLocalCap` at `0x0306`, then channel offsets at `0x0b06`, `0x1306`, and `0x1b06`.
- Every listed register has a matching `_BASE_IDX` macro set to `0`.

The repeated `0x800` spacing between channel instances is an important pattern in this header.

## Control Flow

There is no executable flow. Consumer flow is:

1. Select a UMC channel/register name in AMDGPU UMC or RAS code.
2. Use the `mm...` offset and `_BASE_IDX` with register access helpers.
3. Decode fields using `umc_6_0_sh_mask.h`.
4. Apply version-specific policy in caller code, such as enabling ECC or checking DRAM readiness.

## Dependencies

This header has no direct includes. It depends on AMDGPU's generated register naming conventions and external register-access helpers that know how to use `_BASE_IDX`.

It should be paired with `umc_6_0_sh_mask.h` for field definitions and with `umc_6_0_default.h` when default values are needed.

## Integration Points

ECC control offsets integrate with code that enables or reads ECC control state. UMC configuration offsets integrate with DRAM readiness and controller-configuration checks. Local capability offsets integrate with ECC capability detection.

The four-channel layout is an integration point for higher-level loops that enumerate memory channels and derive the correct channel-specific symbol or offset.

## Risks

Using the wrong channel offset can read or program a different memory-controller channel while producing plausible values. The repeated address pattern reduces duplication but increases copy/paste risk in consumer code.

The offset header does not encode field masks, default values, volatility, or side effects. Callers must not infer bit positions from offsets alone and must preserve unrelated fields when writing shared control registers.

## Test/Build Signals

Build signal is successful compilation of UMC 6.0 AMDGPU paths that reference the channel register names. Runtime validation should verify channel enumeration, ECC control access, DRAM-ready reads, and local capability reads across all four channels on matching hardware.

Regression symptoms include missing ECC enablement, incorrect DRAM-ready reporting, or channel-specific failures that follow one of the offset groups.
