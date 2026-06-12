# Research: sources/linux/sound/soc/uniphier/aio-ld11.c

## Purpose

`aio-ld11.c` supplies SoC-specific UniPhier AIO topology for LD11 and LD20 variants. It does not implement transfer logic; instead it describes hardware ports, software mapping selectors, DAIs, PLL availability, and OF match data consumed by the shared UniPhier AIO core.

## Important APIs/Data Structures

- `uniphier_aio_ld11[]` is the per-endpoint `struct uniphier_aio_spec` table. It maps stream names and group names to `struct uniphier_aio_swmap` selectors for ring buffers, DMA channels, interfaces, and input/output ports.
- `uniphier_aio_pll_ld11[]` marks the available PLL sources: A1/F1/A2/F2/APLL/RX0/USB0/HSC0.
- `uniphier_aio_dai_ld11[]` describes DAI playback/capture capabilities, stream names, formats, rates, channels, and operation tables.
- `uniphier_aio_ld11_spec` and `uniphier_aio_ld20_spec` package specs, DAIs, PLLs, and `addr_ext`.

## Control Flow

At module load, `module_platform_driver()` registers `uniphier_aio_driver`. On device-tree match, the OF match entry passes either the LD11 or LD20 `struct uniphier_aio_chip_spec` to `uniphier_aio_probe()`.

The common probe path uses the specification table to allocate AIO instances and bind DAI IDs to stream routes. Later, ASoC stream startup and hw-params callbacks in the common UniPhier implementation use the DAI operation tables named here (`uniphier_aio_i2s_ld11_ops`, `uniphier_aio_spdif_ld11_ops`, and `uniphier_aio_spdif_ld11_ops2`) to program matching ports.

## Dependencies

This file depends on `aio.h` for stream-name constants, port types, software-map structures, PLL IDs, DAI operation declarations, and shared probe/remove functions. It also depends on ALSA SoC DAI structures and device-tree platform matching.

## Integration Points

The primary integration contract is the `struct uniphier_aio_chip_spec` passed through `.data` in `of_device_id`. DAI stream names must match `uniphier_aio_spec.name` entries so the common core can connect an ALSA DAI to the correct hardware route. The LD20 variant reuses the LD11 topology but sets `addr_ext = 1`, which is documented in `aio.h` as a DMA access mode workaround.

## Risks

The mapping table encodes hardware selector numbers directly; a wrong `rb`, `ch`, `iif`, `oif`, or port selector can silently route audio to the wrong block. LD11 and LD20 share the same DAI/spec tables, so future hardware differences would require splitting the data rather than only toggling `addr_ext`. Compressed S/PDIF uses one-channel DAIs without format/rate fields, relying on the compressed ops path to impose constraints elsewhere.

## Test/Build Signals

Build signals include successful references to all LD11 operation symbols declared in `aio.h`. Runtime validation requires device-tree compatibles `socionext,uniphier-ld11-aio` and `socionext,uniphier-ld20-aio`, probe via `uniphier_aio_probe()`, DAI registration counts matching table sizes, and functional PCM/S/PDIF playback/capture for the declared rates and channel ranges.
