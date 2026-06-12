# Research: sources/linux/sound/soc/meson/axg-spdifin.c

## Purpose
This file implements the AXG SPDIF input DAI. It configures mode detection timers/thresholds, exposes capture rate lock and IEC958 channel-status controls, resets/prepares the input formatter, and registers a capture-only DAI for IEC958 subframes.

## Important APIs and Data Structures
`struct axg_spdifin_cfg` stores the supported mode-rate table and reference clock rate. `struct axg_spdifin` stores config, regmap, refclk, and pclk. Important functions include `axg_spdifin_probe()`, `axg_spdifin_get_dai_drv()`, `axg_spdifin_dai_probe()`, `axg_spdifin_dai_remove()`, `axg_spdifin_prepare()`, `axg_spdifin_sample_mode_config()`, and IEC958/control getters.

The dynamically allocated DAI driver is named `SPDIF Input`, capture-only, 1-2 channels, `SNDRV_PCM_FMTBIT_IEC958_SUBFRAME_LE`, and rates derived from `axg_spdifin_mode_rates[]`.

## Control Flow
Probe allocates state, reads match data, maps registers, initializes regmap, gets pclk/refclk, builds a DAI driver from the mode-rate table, and registers the component. DAI probe enables pclk, sets the reference clock, programs base timer plus per-mode timers and thresholds, enables refclk, and turns on SPDIFIN. Prepare applies output/input reset sequencing. DAI remove disables the block and clocks.

Control reads can report a volatile locked sample rate from `SPDIFIN_STAT0`, select channel-status source A/B, read a full IEC958 status mask, and read the captured IEC958 status bytes through `SPDIFIN_STAT1`.

## Dependencies
The file depends on regmap MMIO, clocks, platform/OF APIs, ASoC control/DAI APIs, PCM rate helpers, and IEC958 ALSA control conventions.

## Integration Points
The platform driver matches `amlogic,axg-spdifin`. AXG sound-card Kconfig implies this driver for AXG cards. It can feed capture front ends through the machine driver and exposes user controls for SPDIF lock/status.

## Risks
The file documents unreliable mode-change IRQ behavior and therefore does not stop streams or notify controls based on mode detection changes. Rate lock can be zero when no signal is detected or detection glitches. Timer/threshold math depends on actual refclk rate after `clk_set_rate()`. Only the AXG rate table is defined.

## Test and Build Signals
Build signals include `SND_MESON_AXG_SPDIFIN` compilation. Runtime signals include DAI rates matching 32-192 kHz mode rates, pclk/refclk enable at DAI probe, `Capture Rate Lock` reporting expected input rates, IEC958 status bytes changing with source material, and capture working after prepare reset sequencing.
