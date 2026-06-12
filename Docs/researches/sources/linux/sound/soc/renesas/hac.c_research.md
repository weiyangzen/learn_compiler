# Research: sources/linux/sound/soc/renesas/hac.c

## Purpose

`hac.c` implements the Hitachi Audio Controller AC97 CPU DAI for SH7760/SH7780. It provides AC97 register read/write/reset bus operations, programs HAC DMA sample width, and registers one or two HAC DAIs depending on CPU subtype.

## Important APIs/Data Structures

- `struct hac_priv` stores the HAC MMIO base; `hac_cpu_data[]` hardcodes subtype-specific controller addresses.
- `hac_ac97_ops` implements AC97 read, write, cold reset, and warm reset.
- `hac_hw_params()` selects 16-bit or 20-bit RX/TX DMA mode bits.
- `sh4_hac_dai[]` exposes playback/capture DAI capabilities for HAC units.
- `sh4_hac_component` is the ASoC component driver.

## Control Flow

Probe installs global AC97 bus ops with `snd_soc_set_ac97_ops()` and registers the component/DAIs. AC97 reads and writes follow the SH manual's polling sequence with local IRQ masking around command register updates. Reset toggles HAC control bits and waits for codec-ready. Remove clears the AC97 ops.

## Dependencies

The driver depends on SuperH CPU subtype configuration, AC97 core APIs, ASoC DAI/component APIs, direct MMIO, delay/polling helpers, and platform device name `hac-pcm-audio`.

## Integration Points

`SND_SOC_SH4_HAC` selects this audio unit, and SH7760 AC97 machine support selects it with the AC97 codec.

## Risks

The source explicitly supports only the first AC97 unit for global AC97 read/write because the ASoC AC97 callbacks do not identify the unit. Hardcoded MMIO addresses and polling timeouts are hardware-specific. Unsupported sample widths fail at `hw_params`.

## Test/Build Signals

Build depends on supported SuperH subtype symbols. Runtime signals include AC97 codec reset/read success, registered `hac-dai.0` and optionally `hac-dai.1`, and correct HACACR DMA width bits for 16-bit or 20-bit streams.
