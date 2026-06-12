# Research: sources/linux/sound/soc/sof/mediatek/mt8195/mt8195-loader.c

## Purpose
This file implements MT8195 HIFIxDSP boot and shutdown register sequences. It programs the alternate reset vector, reset control bits, PDebug enable, and RUNSTALL state needed to start or stop firmware execution.

## Important APIs/Data Structures
Public functions are `sof_hifixdsp_boot_sequence()` and `sof_hifixdsp_shutdown()`. They use register definitions including `DSP_ALTRESETVEC`, `DSP_RESET_SW`, `ADSP_RUNSTALL`, `STATVECTOR_SEL`, `ADSP_BRESET_SW`, `ADSP_DRESET_SW`, and `DSP_PDEBUGBUS0`.

## Control Flow
Boot writes the boot address, asserts RUNSTALL, selects the alternate reset vector, toggles BReset/DReset with a one-microsecond delay, enables PDebug, and clears RUNSTALL to start the core. Shutdown asserts RUNSTALL and BReset/DReset.

## Dependencies
It depends on MT8195 register definitions and SOF DSP register update/write wrappers.

## Integration Points
`mt8195_run()` calls the boot sequence with DSP-view SRAM base. Suspend calls shutdown after idle polling and before powering off SRAM/clocks.

## Risks
The sequence is hardware-timed and order-sensitive. Releasing RUNSTALL before reset/vector setup can boot invalid code. Shutdown only stalls/resets; caller must handle SRAM and clock power-down.

## Test/Build Signals
Runtime signals include successful firmware-ready notification after boot and no boot timeout. Suspend logs should not show DSP still active unless idle polling timed out before forced shutdown.
