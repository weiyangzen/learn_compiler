# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v4.5.c

## Purpose

This file defines the GSI register table for IPA v4.5/GSI v2.5 hardware. It uses the newer v4 register address block beginning at channel context offset `0x0000f000`.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v4_5`.
- Defines channel context, QoS, scratch, and doorbell descriptors with `0x80` channel stride.
- Defines event-ring context, scratch, and doorbell descriptors with matching event stride.
- Provides command, status, `HW_PARAM_2`, interrupt, error-log, and scratch descriptors.
- `CH_C_CNTXT_1` uses a widened ring-length field relative to early v3 layouts, and `CH_C_QOS` includes prefetch, empty-threshold, and byte-doorbell fields.

## Control Flow

- No functions run from this file; it is a static descriptor provider.
- GSI core code selects `gsi_regs_v4_5`, then uses descriptor offsets and masks for channel programming, event-ring programming, command submission, interrupt handling, and diagnostics.

## Dependencies

- `gsi_reg.h` supplies register and field IDs.
- `ipa_version.h` supplies `GSI_EE_AP`.
- `reg.h` supplies descriptor macros and helper-compatible structures.
- Linux bit helpers define masks.

## Integration Points

- Version selection ties this table to IPA v4.5 data.
- Channel/event register descriptors are consumed by GSI channel and event-ring lifecycle code.
- `HW_PARAM_2` integrates with hardware capability reporting.
- Interrupt descriptors are consumed by the GSI interrupt controller layer.

## Risks

- Address block changes from earlier versions make accidental reuse of v3/v4.0 tables hazardous.
- QoS field masks must stay aligned with GSI code that encodes prefetch and doorbell behavior.
- `reg_array[]` must include all IDs expected by common GSI code for this hardware generation.

## Test/Build Signals

- Build signal is successful export of `gsi_regs_v4_5`.
- Runtime signals include channel and event-ring bring-up, correct interrupt masks, and no descriptor warnings.
- Hardware smoke tests should include data transfer and interrupt moderation on IPA v4.5 platforms.
