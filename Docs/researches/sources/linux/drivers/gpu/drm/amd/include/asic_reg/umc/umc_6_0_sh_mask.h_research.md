# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_sh_mask.h

## Purpose

`umc_6_0_sh_mask.h` defines bit masks and shifts for the UMC 6.0 ECC control, UMC configuration, and local capability registers. It is the field-layout companion to the UMC 6.0 offset and default headers.

The file is compile-time register metadata only; it provides no runtime access helpers or policy.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_0_SH_MASK_HEADER`.

- `UMCCH0_0_EccCtrl__RdEccEn_MASK` and `UMCCH0_0_EccCtrl__RdEccEn__SHIFT` describe the read-ECC-enable field at bit `0xa`.
- `UMCCH0_0_EccCtrl__WrEccEn_MASK` and `UMCCH0_0_EccCtrl__WrEccEn__SHIFT` describe the write-ECC-enable field at bit `0x0`.
- `UMCCH0_0_UMC_CONFIG__DramReady_MASK` and shift `0x1f` describe the DRAM-ready status bit.
- `UMCCH0_0_UmcLocalCap__EccDis_MASK` and shift `0x0` describe the local ECC-disabled capability/status bit.

Although the offset header lists four channels, this mask header names fields through the `UMCCH0_0` register prefix, following the generated convention for fields shared by the channel instances.

## Control Flow

There is no control flow. Consumer flow is:

1. Read or prepare a UMC 6.0 register value using an offset from `umc_6_0_offset.h`.
2. Use this file's masks and shifts to test or update ECC enablement, DRAM readiness, or ECC disable status.
3. Write back only through caller-controlled read-modify-write sequences when the register is writable.

## Dependencies

The header has no includes and defines no types or functions. It depends on the UMC 6.0 register layout and on consumers pairing these field definitions with compatible UMC 6.0 offsets.

Register access, channel enumeration, locking, and any hardware sequencing are provided by AMDGPU code outside this file.

## Integration Points

The ECC enable bits integrate with UMC initialization and RAS setup. `DramReady` integrates with memory-controller readiness checks during bring-up, reset, or resume. `EccDis` integrates with capability detection and decisions about whether ECC reporting can be enabled or trusted.

## Risks

The channel-zero naming can be misread as channel-zero-only even though consumers may apply the same field layout to other channel offsets. Conversely, using the field layout on a different UMC revision can silently decode unrelated bits.

Writes to ECC control should preserve unrelated register fields and follow any hardware-required order. `DramReady` and `EccDis` should be treated according to their access type; this header does not state whether they are read-only, sticky, or firmware-initialized.

## Test/Build Signals

Build signal is successful compilation of UMC 6.0 code with no missing field macros. Runtime validation should cover ECC enable state, DRAM-ready status, and ECC-disabled reporting across the channels exposed by `umc_6_0_offset.h`.

Failures are likely to surface as ECC not being enabled, readiness waits behaving incorrectly, or RAS capability detection being wrong.
