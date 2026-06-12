# Research: sources/linux/sound/soc/uniphier/aio-pxs2.c

## Purpose

`aio-pxs2.c` provides the UniPhier PXs2-specific AIO description. It defines the available PCM and S/PDIF endpoints, their software-map selectors, DAI capabilities, PLL availability, and the platform driver binding for the PXs2 compatible string.

## Important APIs/Data Structures

- `uniphier_aio_pxs2[]` lists line, aux, HDMI, and IEC endpoints using `struct uniphier_aio_spec`.
- Each `.swm` entry records port type (`PORT_TYPE_I2S` or `PORT_TYPE_SPDIF`), direction, ring-buffer selector, DMA channel selector, interface selector, and hardware port ID.
- `uniphier_aio_pll_pxs2[]` enables A1/F1/A2/F2/APLL/HSC0 PLL entries.
- `uniphier_aio_dai_pxs2[]` registers grouped I2S DAIs for HDMI/line/aux and PCM/compressed S/PDIF DAIs using PXs2 operation tables.
- `uniphier_aio_pxs2_spec` is the data payload handed to the common driver.

## Control Flow

The module registers a platform driver named `snd-uniphier-aio-pxs2`. Device-tree matching on `socionext,uniphier-pxs2-aio` selects `uniphier_aio_pxs2_spec`. Common probe and remove are delegated to `uniphier_aio_probe()` and `uniphier_aio_remove()`.

After registration, ASoC uses the DAI table to expose playback/capture endpoints. The common UniPhier DAI ops use the matching `struct uniphier_aio_spec` entries to program channel/ring-buffer maps and port configuration. PCM S/PDIF DAIs use `uniphier_aio_spdif_pxs2_ops`, while compressed IEC DAIs use `uniphier_aio_spdif_pxs2_ops2`.

## Dependencies

The file depends on `aio.h`, ALSA SoC DAI declarations, module/platform-driver infrastructure, and OF device matching. It depends on shared UniPhier implementation files for actual register programming, DMA registration, and compressed stream behavior.

## Integration Points

The endpoint group names (`AUD_GNAME_HDMI`, `AUD_GNAME_LINE`, `AUD_GNAME_AUX`) allow one DAI to expose both playback and capture when appropriate. PXs2-specific operation tables are external symbols declared in `aio.h`. The topology integrates with the shared AIO core through `struct uniphier_aio_chip_spec`.

## Risks

Hardware selector constants are encoded as table data and are not validated locally. The S/PDIF PCM and compressed entries reuse the same hardware ring buffer/channel/port selectors, so concurrent use must be constrained by higher ASoC routing/runtime behavior. `addr_ext` is set to zero, unlike LD20, so a wrong SoC classification could hit DMA-addressing problems.

## Test/Build Signals

Build success requires the PXs2 operation symbols and shared `uniphier_aio_probe/remove` symbols. Runtime test signals include probe against the PXs2 compatible, registration of seven DAIs, working 48 kHz S32_LE PCM for HDMI/line/aux/IEC, and compressed IEC playback through the two one-channel compressed output DAIs.
