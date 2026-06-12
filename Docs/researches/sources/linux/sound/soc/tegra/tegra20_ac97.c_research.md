# Research: sources/linux/sound/soc/tegra/tegra20_ac97.c

## Purpose
This file implements the Tegra20 AC97 ASoC controller driver. It provides AC97 codec bus operations, PCM playback and capture DAIs, DMA setup, FIFO trigger control, controller clock/reset handling, GPIO-based codec reset/sync handling, and regmap access control.

## Important APIs and Data Structures
Runtime state is `struct tegra20_ac97` from `tegra20_ac97.h`. The global `workdata` supports legacy ASoC AC97 bus callbacks. `tegra20_ac97_ops` supplies codec read, write, reset, and warm-reset callbacks to `snd_soc_set_ac97_ops()`.

The DAI operation table contains `tegra20_ac97_probe()` for DMA data setup and `tegra20_ac97_trigger()` for FIFO/control-bit transitions. Regmap callbacks classify control, command, status, FIFO scratch, and FIFO data registers.

## Control Flow
Probe allocates state, gets the `ac97` reset and controller clock, maps registers, creates regmap, obtains codec reset and sync GPIOs, prepares playback and capture DMA addresses, asserts/deasserts controller reset around clock enable, installs global AC97 ops, registers the component and DAI, registers the Tegra PCM platform, and finally assigns `workdata`.

Codec read/write operations issue commands through `TEGRA20_AC97_CMD` and poll status or busy bits with a 100 ms timeout. Cold and warm resets toggle GPIO lines and poll codec-ready status. Stream trigger enables or disables playback empty and capture full FIFO interrupts plus AC97 PCM/stream control bits.

## Dependencies
The driver depends on clocks, reset controls, GPIO descriptors, MMIO, regmap, jiffies/time helpers, ASoC AC97 APIs, DMAEngine PCM data structures, and the Tegra PCM platform helpers from `tegra_pcm.h`.

## Integration Points
It matches `nvidia,tegra20-ac97`, registers DAI `tegra-ac97-pcm`, and integrates with the legacy AC97 core through global AC97 bus ops. DMA points to `TEGRA20_AC97_FIFO_TX1` and `TEGRA20_AC97_FIFO_RX1`. Machine drivers use the registered PCM DAI and external AC97 codec.

## Risks
The legacy AC97 API allows only one AC97 codec, enforced by global `workdata` and global ops. Read/write/reset polling does not return timeout errors to callers. GPIO reset/sync properties are mandatory. Error paths must clear AC97 ops and disable clocks correctly. Regmap marks FIFO registers precious to avoid accidental cache/debug reads consuming data.

## Test and Build Signals
Build signals include successful compilation with Tegra PCM and AC97 support. Runtime signals include probe with clock/reset/GPIO resources present, AC97 codec reset reaching codec-ready, successful codec register reads/writes, stereo 16-bit playback/capture at 8-48 kHz, FIFO interrupt enable changes on triggers, and clean removal clearing global AC97 ops.
