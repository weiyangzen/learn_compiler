# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v4.11.c

## Purpose

This file defines GSI register descriptors for IPA v4.11/GSI v2.11 hardware. It largely follows the late-v4 layout with v4.11-specific exported table naming and register offsets.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v4_11`.
- Defines channel context, channel QoS, scratch, and doorbell descriptors in the `0x0000f000` channel block.
- Defines event context and event doorbell descriptors in the `0x00010000` event block.
- Defines `GSI_STATUS`, command registers, `HW_PARAM_2`, context interrupt registers, `ERROR_LOG`, and `CNTXT_SCRATCH_0`.
- Uses `reg_array[]` as the descriptor lookup table.

## Control Flow

- Static descriptors are compiled into the driver.
- GSI initialization selects the v4.11 table and all subsequent MMIO paths go through the generic descriptor helpers.
- Channel/event indices are translated to offsets with the static stride values.

## Dependencies

- Depends on `gsi_reg.h`, `ipa_version.h`, and `reg.h`.
- Uses Linux bit helper macros.
- Offset formulas depend on `GSI_EE_AP`.

## Integration Points

- Integrated by version-specific IPA data for v4.11 platforms.
- Channel and event descriptors support GSI ring programming.
- Interrupt descriptors support GSI ISR setup and acknowledgement.
- Error descriptors support hardware fault logging.

## Risks

- v4.11 is close to v4.9/v4.5, so accidental use of the wrong table might build cleanly but address the wrong hardware details.
- Capability fields in `HW_PARAM_2` must match what common GSI code expects.
- Missing descriptors in `reg_array[]` can fail only when less common interrupt or diagnostic paths run.

## Test/Build Signals

- Build signal is successful linkage of `gsi_regs_v4_11`.
- Runtime signal is successful probe, ring setup, data transfer, interrupt handling, and error-log clear on v4.11 hardware.
- Register-helper warnings indicate enum/table drift.
