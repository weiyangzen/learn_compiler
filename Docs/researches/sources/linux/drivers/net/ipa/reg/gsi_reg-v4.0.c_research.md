# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v4.0.c

## Purpose

This file provides the GSI register descriptor set for IPA v4.0/GSI v2.0 hardware. It preserves the older register address ranges while adding v4-era QoS and hardware-parameter field definitions.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v4_0`.
- Defines `CH_C_QOS` with `USE_ESCAPE_BUF_ONLY` in addition to WRR, prefetch, and doorbell-engine fields.
- Defines `HW_PARAM_2` with SDMA and read/write-engine capability fields.
- Defines the standard GSI channel context, event context, doorbell, command, status, interrupt, error-log, and scratch descriptors.
- `reg_array[]` is the version-specific register lookup table consumed through `struct regs`.

## Control Flow

- Static initialization creates descriptors at build time.
- Runtime GSI code selects `gsi_regs_v4_0`, fetches descriptors by ID, and computes direct or strided offsets for MMIO.
- Capability reads from `HW_PARAM_2` influence how the GSI layer interprets available hardware features.

## Dependencies

- Depends on `gsi_reg.h`, `ipa_version.h`, and `reg.h`.
- Uses `BIT()` and `GENMASK()` to encode field positions.
- Relies on `GSI_EE_AP` in offset expressions.

## Integration Points

- Integrated by GSI version selection for IPA v4.0 platforms.
- Channel QoS and context descriptors are used during GSI channel programming.
- Event-ring descriptors are used for event-ring programming and interrupt moderation.
- Interrupt and error descriptors integrate with GSI ISR and diagnostics paths.

## Risks

- The QoS layout differs from v3.x and later v4.9/v5.0 layouts; applying the wrong table would program reserved bits or omit required fields.
- Hardware capability masks must match the silicon reference manual or resource discovery will be wrong.
- Shared-looking offsets across versions can hide version-specific bitfield changes during review.

## Test/Build Signals

- Build signal is successful compilation and linkage of `gsi_regs_v4_0`.
- Runtime signals include correct channel/event setup, no register-helper warnings, and expected `HW_PARAM_2` decode values.
- Interrupt tests should exercise channel, event, IEOB, global, and GSI interrupt registers.
