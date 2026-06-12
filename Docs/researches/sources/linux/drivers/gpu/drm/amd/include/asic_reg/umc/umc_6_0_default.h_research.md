# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_default.h

## Purpose

`umc_6_0_default.h` defines reset/default values for the small UMC 6.0 register subset represented in this group. It gives driver code and register validation tools symbolic defaults for ECC control, UMC configuration, and local capability registers.

The file is a generated constant header and contains no executable behavior.

## Important APIs/Data Structures

The public API is guarded by `_umc_6_0_DEFAULT_HEADER` and consists of three default-value macros:

- `mmUMCCH0_0_EccCtrl_DEFAULT` is `0x00000000`.
- `mmUMCCH0_0_UMC_CONFIG_DEFAULT` is `0x00000203`.
- `mmUMCCH0_0_UmcLocalCap_DEFAULT` is `0x00000000`.

Unlike the offset header, this file defines defaults only for the channel-zero register names. Consumers that compare other channels must account for how the hardware or generated register layer aliases defaults across instances.

## Control Flow

There is no runtime control flow. The practical usage flow is:

1. Include UMC 6.0 offset, default, and shift/mask headers.
2. Read a UMC register through AMDGPU register access code.
3. Compare the value with the matching `..._DEFAULT` macro when validating reset state, bring-up assumptions, or diagnostics.
4. Use the shift/mask header to interpret individual fields if the default differs from observed hardware state.

## Dependencies

This header has no includes, types, or functions. It depends on the UMC 6.0 naming convention used by `umc_6_0_offset.h` and `umc_6_0_sh_mask.h`.

It also depends on the hardware register specification for the semantic meaning of default values. The header itself does not say whether a field is read-only, writable, sticky, strap-derived, or initialized by firmware.

## Integration Points

The ECC control default integrates with ECC enable/disable setup and validation. The UMC configuration default integrates with DRAM-ready and controller configuration checks. The local capability default integrates with ECC capability or disable reporting.

These defaults are useful for diagnostics and for code that wants to reason about register state before or after firmware and driver programming.

## Risks

Default values can be misleading if firmware, boot loaders, straps, or hardware initialization have already changed the register before the driver reads it. Treating a default as a required live value can create false failures.

Using UMC 6.0 defaults with another UMC revision can hide real differences in reset state. The file also does not provide defaults for all channel-specific macro names present in the offset header, so callers must not assume a one-to-one default macro for every offset macro.

## Test/Build Signals

Build signal is successful inclusion with UMC 6.0 code and no missing default symbols. Runtime validation can compare early register reads against these defaults where the hardware specification says the values are stable at that point.

Failures usually appear as register-dump mismatches or incorrect ECC/DRAM-ready assumptions rather than standalone unit-test failures.
