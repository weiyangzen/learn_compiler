# Research: sources/linux/sound/soc/kirkwood/armada-370-db.c

## Purpose

This file implements the ASoC machine driver for the Marvell Armada 370 Development Board, wiring the Kirkwood/MVEBU audio controller to CS42L51 analog audio and S/PDIF input/output codecs.

## Important APIs and Data Structures

- `a370db_hw_params()` sets the CS42L51 codec sysclk based on sample rate.
- Three DAI links cover analog I2S, S/PDIF output, and S/PDIF input.
- `a370db_dapm_widgets` and `a370db_route` define output and input jack routing.
- `a370db` is the `snd_soc_card`.

## Control Flow

Probe assigns the card device, parses `marvell,audio-controller` and `marvell,audio-codec` phandles, shares the same CPU/platform node across all links, assigns each codec node, then registers the card.

## Dependencies

The driver depends on OF data, the Kirkwood `i2s` and `spdif` CPU DAIs, CS42L51, S/PDIF DIT/DIR codecs, and ASoC DAPM/card APIs.

## Integration Points

It binds to `marvell,a370db-audio` and integrates the board-level codec clocking/routing with the common Kirkwood audio controller driver.

## Risks

The codec phandle indexes are positional, so DT ordering must match analog, S/PDIF out, and S/PDIF in. The route table has duplicate `AIN1L` entries, which may be intentional or a copy mistake. Unsupported rates default to 44.1 kHz clocking.

## Test and Build Signals

With `CONFIG_SND_KIRKWOOD_SOC_ARMADA370_DB`, the module should compile and register an `a370db` card. Runtime signals are successful phandle parsing, codec sysclk programming, and visible analog/S/PDIF PCM devices.
