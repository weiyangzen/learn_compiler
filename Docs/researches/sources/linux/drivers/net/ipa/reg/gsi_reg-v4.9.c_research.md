# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v4.9.c

## Purpose

This file defines the GSI register descriptor table for IPA v4.9/GSI v2.9 hardware. It captures v4.9-specific channel protocol and QoS field expansions while retaining the v4 register address block.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v4_9`.
- `CH_C_CNTXT_0` includes `CHTYPE_PROTOCOL_MSB` and keeps endpoint/channel ownership and state fields.
- `CH_C_CNTXT_1` uses a 20-bit channel ring-length mask.
- `CH_C_QOS` includes WRR, prefetch mode, empty-level threshold, and byte-doorbell fields.
- Standard event context, doorbell, command, status, `HW_PARAM_2`, interrupt, error-log, and scratch descriptors are present.
- `reg_array[]` binds enum IDs to descriptors for generic access.

## Control Flow

- This is static data with no runtime branches.
- Runtime code uses `gsi_regs_v4_9` to compute offsets and encode/decode fields for GSI operations.
- Per-channel and per-event registers use `reg_n_offset()` with the descriptor stride.

## Dependencies

- Depends on `gsi_reg.h`, `ipa_version.h`, and `reg.h`.
- Uses Linux `BIT()` and `GENMASK()`.
- Offset formulas use the AP execution environment ID.

## Integration Points

- Selected by IPA/GSI version matching for v4.9 platforms.
- Used by channel setup where the protocol MSB and widened ring-length field matter.
- Used by event-ring setup, doorbell writes, command issue, interrupt handling, and error diagnostics.

## Risks

- The v4.9 protocol field split is version-sensitive; older code that ignores `CHTYPE_PROTOCOL_MSB` can program the wrong protocol.
- QoS field changes can break performance or doorbell semantics if masks drift.
- Shared register names across versions can encourage copy/paste changes without checking bit positions.

## Test/Build Signals

- Build signal is successful compilation of `gsi_regs_v4_9`.
- Runtime signal is correct GSI channel protocol selection and stable data transfer on v4.9 hardware.
- Descriptor mismatch should surface as `WARN()` output from register helpers or failed channel/event-ring programming.
