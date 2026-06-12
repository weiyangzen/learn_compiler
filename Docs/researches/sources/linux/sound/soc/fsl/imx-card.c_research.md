# Research: sources/linux/sound/soc/fsl/imx-card.c

## Purpose
`imx-card.c` is a flexible i.MX ASoC machine driver for codec cards described by child DAI-link nodes. It handles normal links and ASRC DPCM links, codec-specific clock/rate/channel constraints, TDM/DSD format decisions, DAPM routes, and card registration from DT.

## Important APIs/Data Structures
- `enum codec_type` distinguishes dummy, AKM, Cirrus, and WM codecs.
- `struct imx_card_plat_data` stores codec-specific rate/channel tables and MCLK multiplier tables.
- `struct dai_link_data` tracks slots, slot width, CPU sysclk ID, and one-to-one MCLK/BCLK ratio.
- `struct imx_card_data` owns the `snd_soc_card`, platform data, generated link data, ASRC settings, and DAPM routes.
- Key callbacks include `imx_aif_startup()`, `imx_aif_hw_params()`, `imx_aif_shutdown()`, and `be_hw_params_fixup()`.

## Control Flow
Probe allocates card and platform data, then `imx_card_parse_of()` parses the card name, optional routing, and each child link. Each link reads `link-name`, CPU and optional codec nodes, DAI format, direction flags, TDM slots, and ASRC properties. Startup installs codec-specific rate and channel constraints. During `hw_params`, the driver selects I2S/PDM/TDM behavior, sets CPU and codec formats, configures TDM slots, computes MCLK from codec tables or DSD defaults, and programs CPU and codec sysclks. Probe later builds DAPM routes based on detected codec type, adjusts FE directions when ASRC BE links are present, and registers the card.

## Dependencies
- Uses OF child-node bindings with `cpu`, optional `codec`, `link-name`, `fsl,asrc-*`, `fsl,mclk-equal-bclk`, and TDM properties.
- Depends on ASoC simple-card utilities, graph direction parsing, SAI clock IDs from `fsl_sai.h`, and codec DAI naming conventions.
- ASRC links are identified by link-name prefixes `"HiFi-ASRC-FE"` and `"HiFi-ASRC-BE"`.

## Integration Points
- Platform compatible is `"fsl,imx-audio-card"`.
- Integrates SAI CPU DAIs, optional codecs, dummy codecs, and optional ASRC front/back-end DPCM links.
- DAPM route names such as `"CPU-Playback"`, `"ASRC-Playback"`, `"CPU-Capture"`, and codec playback/capture widgets connect generated paths.

## Risks
- Codec type detection depends on exact codec DAI names.
- MCLK calculation tables are codec-specific and can reject or misclock unusual rate/slot combinations.
- Static constraint-list objects in startup are reused across streams, so concurrent streams rely on serialized ALSA constraint setup.
- ASRC behavior depends on link-name string prefixes and exactly three links for FE/BE routing setup.

## Test/Build Signals
- Build requires ASoC, simple-card utilities, and the relevant CPU/codec drivers.
- Runtime signals include card registration, correct `hw_params` for PCM/TDM/DSD, and valid ASRC FE/BE constraints.
- Test matrix should cover each supported codec DAI name, TDM and non-TDM modes, DSD formats, ASRC old/new format properties, and invalid DT nodes.
