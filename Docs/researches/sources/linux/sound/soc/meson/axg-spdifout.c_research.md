# Research: sources/linux/sound/soc/meson/axg-spdifout.c

## Purpose
This file implements the AXG SPDIF output DAI. It programs SPDIF output formatting, channel-status words, clock rates, mute/valid-bit handling, DAPM input source selection, playback controls, and trigger-time enable/disable.

## Important APIs and Data Structures
`struct axg_spdifout` stores regmap, MCLK, and pclk. Important functions include `axg_spdifout_probe()`, `axg_spdifout_startup()`, `axg_spdifout_shutdown()`, `axg_spdifout_hw_params()`, `axg_spdifout_trigger()`, `axg_spdifout_mute()`, `axg_spdifout_sample_fmt()`, `axg_spdifout_set_chsts()`, and `axg_spdifout_set_bias_level()`.

The DAI is named `SPDIF Output`, playback-only, 1-2 channels, rates 32-192 kHz, and formats `S8`, `S16_LE`, `S20_LE`, and `S24_LE`. DAPM exposes `IN 0..2` and `SRC SEL`; controls include playback volume/switch, gain enable, and channel mix.

## Control Flow
Probe maps registers, initializes regmap, gets pclk and mclk, and registers the component/DAI. Bias prepare/standby enables or disables MCLK. Startup enables pclk, disables the block, initializes data selection, manual V/C/U control, and swap configuration. `hw_params` sets MCLK to `rate * 128`, programs channel mask and FIFO sample packing from channels/physical width, computes MSB position from sample width, and writes IEC958 consumer channel-status words. Trigger applies reset sequencing and enables/disables SPDIFOUT. Mute toggles the SPDIF valid bit.

## Dependencies
The file depends on clock APIs, regmap MMIO, platform/OF APIs, ASoC DAI/DAPM/control APIs, PCM parameter helpers, and IEC958 helper `snd_pcm_create_iec958_consumer_hw_params()`.

## Integration Points
The platform driver matches `amlogic,axg-spdifout`. AXG cards can route FRDDR output through the `SPDIF Output` DAI using the `SRC SEL` mux. Kconfig implies `SND_SOC_SPDIF` and common AXG audio clocks.

## Risks
The file notes hardware documentation has inverted meaning for manual V/U/C select bits; changing these fields requires receiver validation. Supported physical widths are 8, 16, and 32, while advertised sample widths include 20/24 that resolve through physical-width packing. MCLK must be active through component bias for `hw_params` programming. Mute uses validity rather than zeroing samples.

## Test and Build Signals
Build signals include `SND_MESON_AXG_SPDIFOUT` compilation with IEC958 helpers. Runtime signals include correct MCLK at `rate * 128`, receivers reporting expected IEC958 channel status, source mux routing from selected input, valid-bit mute behavior, and clean enable/disable reset sequencing on trigger.
