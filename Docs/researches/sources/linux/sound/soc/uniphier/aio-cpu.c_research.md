# Research: sources/linux/sound/soc/uniphier/aio-cpu.c

## Purpose
This file implements the UniPhier AIO ASoC CPU DAI and component driver. It binds SoC-specific AIO specs to runtime substreams, handles DAI clock/PLL/format callbacks, PCM startup/hw_params/prepare, suspend/resume, volume controls, and the shared platform probe/remove used by LD11/PXs2 modules.

## Important APIs/Data Structures
Important functions include `uniphier_aio_set_sysclk()`, `uniphier_aio_set_pll()`, `uniphier_aio_set_fmt()`, PCM DAI callbacks, `uniphier_aio_dai_probe/remove()`, LD11/PXs2 probe variants, suspend/resume helpers, and exported `uniphier_aio_probe()`/`uniphier_aio_remove()`. It exports six DAI ops tables for I2S/SPDIF on LD11 and PXs2, including compressed variants with `compress_new = snd_soc_new_compress`. The component driver provides six output volume controls.

## Control Flow
DAI probe matches each DAI name/direction to a hardware spec, initializes substream mapping and volume defaults, enables IEC output glue, initializes the chip, and marks the chip active. PCM startup sets substream mode and calls `aio_init()`. `hw_params` maps common rates to 12.288 MHz or 11.2896 MHz, auto-selects a PLL/divider, stores params, marks the substream configured, resets port/SRC, and restores volume. Prepare programs port, SRC, port enable, interface, and optional converter channel settings. Probe allocates chip state from OF match data, gets syscon/clock/reset, allocates AIO instances and PLL copies, enables clock/reset, registers component/DAIs, and registers the AIO DMA platform.

## Dependencies
The file depends on ASoC DAI/component APIs, OF match data, syscon regmap lookup, clocks, reset controls, and the AIO core/DMA helpers declared in `aio.h`.

## Integration Points
SoC-specific LD11/PXs2 drivers call exported probe/remove and provide chip specs/DAI arrays. `aio-core.c` performs the actual hardware programming. `aio-compress.c` is connected through compressed DAI ops. The platform probe registers both the component and the DMA platform for PCM/compress data movement.

## Risks
`uniphier_aio_vol_put()` returns 0 even after changing volume, so userspace may not receive a "changed" indication. `uniphier_aio_compress`-capable DAI ops only exist for the `ops2` SPDIF variants. Auto PLL selection depends on enabled PLL descriptors and exact divider matches. Suspend/resume uses shared `num_wup_aios` accounting across active DAIs, so imbalance would affect clock/reset gating.

## Test/Build Signals
Build requires SoC-specific spec objects and AIO core/DMA symbols. Runtime signals include errors for unsupported PLL/sysclk/format/rate, successful component and platform registration, available mixer controls like `PCMOUT1 Volume`, and correct resume reinitialization for active configured streams.
