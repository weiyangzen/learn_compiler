# Research: sources/linux/sound/soc/intel/boards/sof_sdw_common.h

## Purpose
This header defines common constants, context state, and HDMI helper prototypes for Intel SOF SoundWire machine drivers.

## Important APIs and Data Structures
It defines maximum HDMI/CPU DAI counts, SoundWire bidirectional PDI base, group count, HDMI-count enums, SSP bit masks, legacy/deprecated quirk bits, BT offload bitfields, and `struct intel_mc_ctx`. It declares `sof_sdw_hdmi_init()` and `sof_sdw_hdmi_card_late_probe()`.

## Control Flow
The header has no runtime control flow. Its constants and bitfields guide runtime link creation in `sof_sdw.c`.

## Dependencies
It depends on Linux bit/type helpers, ASoC, SoundWire ASoC utilities, and `sof_hdmi_common.h`.

## Integration Points
`sof_sdw.c` embeds `intel_mc_ctx` in `asoc_sdw_mc_private`, while `sof_sdw_hdmi.c` uses the same context to save HDMI components and build controls.

## Risks
Several quirk bits are marked deprecated but remain defined; new code must avoid relying on unsupported behavior. Bitfield capacity for BT SSP and SSP masks limits future expansion.

## Test and Build Signals
Build validates that SoundWire utility types and HDMI common structures are visible. Runtime signals are produced by the `.c` files that consume these constants.
