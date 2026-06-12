# Research: sources/linux/sound/soc/fsl/fsl-asoc-card.c

## Purpose

This file implements the generic Freescale/NXP ASoC machine card driver named `fsl-asoc-card`. It builds an ALSA SoC card from device-tree phandles, binds a Freescale CPU DAI to one or two codecs, and optionally inserts an ASRC DPCM front-end/back-end path. It also handles codec-specific clock policy, AUDMUX setup for SSI, AC97 special handling, SPDIF direction handling, and optional headphone/mic jack notifiers.

## Important APIs and Data Structures

- `struct codec_priv` stores per-codec MCLK, FLL, PLL, and sysclk identifiers used by codec DAI callbacks.
- `struct cpu_priv` stores CPU DAI sysclk ids, rates, directions, TDM slot width/count, and optional sample-rate-based sysclk ratios.
- `struct fsl_asoc_card_priv` owns three DAI links: normal HiFi, optional ASRC front-end, and optional ASRC back-end. It also tracks stream state, selected sample rate/format, ASRC back-end rate/format, DAI format, and simple-card jack state.
- `fsl_asoc_card_hw_params()` applies CPU sysclk/TDM settings and starts codec FLL/PLL paths when the codec requires one.
- `fsl_asoc_card_hw_free()` tears down codec FLL/PLL once all active streams are gone.
- `be_hw_params_fixup()` forces ASRC back-end rate and format to the device-tree-provided `fsl,asrc-rate` and `fsl,asrc-format` or legacy width-derived format.
- `fsl_asoc_card_audmux_init()` configures i.MX AUDMUX ports based on clock provider format and AC97 mode.
- `fsl_asoc_card_spdif_init()` supports new and old SPDIF bindings and restricts DAI directions according to DIT/DIR availability.
- `fsl_asoc_card_late_probe()` sets codec sysclk and applies AC97 slot selection.
- `fsl_asoc_card_probe()` is the central card-construction routine and registers the card via `devm_snd_soc_register_card()`.

## Control Flow

Probe allocates `fsl_asoc_card_priv`, resolves CPU, codec, and optional ASRC phandles, reads codec clock rates, initializes default three-link templates, and selects card-specific settings from the machine compatible string. It then optionally overrides MCLK ids and DAI clock-provider format from device tree, configures CPU-specific details for SSI/ESAI/SAI, fills normal DAI link components, and if an ASRC platform exists fills the FE and BE DPCM links and ASRC constraints. Card registration happens before optional jack notifier registration.

At runtime, `hw_params` records current user stream format/rate, sets the CPU DAI sysclk and TDM slots, then starts codec PLL/FLL where configured. `hw_free` clears the stream bit and, once the last stream stops, switches codec sysclk away from FLL and disables PLL. Jack notifier callbacks toggle DAPM pins for `Ext Spk` and `DMIC`.

## Dependencies

This driver depends on ASoC core APIs, simple-card jack helpers, device-tree parsing, clocks, I2C/platform device lookup, optional AC97 support, i.MX AUDMUX helpers, CPU DAI headers for ESAI/SAI clock ids, and codec headers for codec-specific clock ids. It assumes CPU DAI nodes named `ssi`, `esai`, `sai`, or `spdif` for several setup branches.

## Integration Points

- Device-tree compatibles under `fsl_asoc_card_dt_ids` select codec and board policy.
- `audio-cpu`, legacy `ssi-controller`/`spdif-controller`, `audio-codec`, and optional `audio-asrc` phandles define the card graph.
- ASRC integration uses the second and third DAI links, `audio_map` ASRC routes, and ASRC node properties.
- SSI routes through `imx_audmux_v2_configure_port()`.
- Codec DAIs receive `set_sysclk()` and sometimes `set_pll()` calls.
- Optional jack GPIO properties are passed to `simple_util_init_jack()`.

## Risks

- `codec_dai_name` and `codec_dev_name` are filled only through compatible branches and device discovery; incorrect DT compatible strings or missing codec devices can defer or fail probe.
- ASRC DPCM setup relies on matching ASRC node properties in both this card and `fsl_asrc.c`; inconsistent rate/format values can produce unusable BE constraints.
- `priv->streams` is a simple bitmask updated without locking in `hw_params`/`hw_free`; concurrent stream transitions should be considered when changing clock teardown behavior.
- AUDMUX configuration is sensitive to master/provider interpretation and one-based DT port numbering.
- Some branches assume playback-only or capture-only routing; adding codecs can accidentally leave DAPM routes inconsistent.

## Test and Build Signals

- Build coverage requires `CONFIG_SND_SOC_FSL_ASOC_CARD`-style inclusion with codec headers enabled for referenced clock ids.
- Device-tree validation should cover every compatible in `fsl_asoc_card_dt_ids`, plus old SPDIF and old ASRC width bindings.
- Runtime smoke tests should include normal playback/capture, ASRC DPCM playback/capture, codec PLL users, SSI AUDMUX boards, AC97, and jack GPIO insertion/removal.
- Useful failure signals are `snd_soc_register_card failed`, `failed to init audmux`, `failed to get output rate`, `failed to decide output format`, and codec `set_sysclk`/`set_pll` errors.
