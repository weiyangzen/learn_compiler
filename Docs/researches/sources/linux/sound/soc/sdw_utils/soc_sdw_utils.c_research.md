# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_utils.c

## Purpose
This is the central SoundWire ASoC utility file. It declares codec capability metadata, generic card widgets/controls, runtime init dispatch, SoundWire stream operation wrappers, DAI-link construction helpers, endpoint counting/parsing, and cleanup/late-probe loops.

## Important APIs/Data Structures
- `codec_info_list[]` maps SoundWire vendor/part/version IDs to name prefixes, DAI definitions, callbacks, widgets, controls, quirks, aux devices, and stream ops.
- Generic widget/control arrays cover DMIC, headset, speaker, left/right speakers, four speakers, and RT700-specific names.
- Lookup helpers: `asoc_sdw_find_codec_info_part()`, `asoc_sdw_find_codec_info_acpi()`, and `asoc_sdw_find_codec_info_dai()`.
- Runtime helpers: `asoc_sdw_rtd_init()`, `asoc_sdw_startup()`, `asoc_sdw_prepare()`, `asoc_sdw_trigger()`, `asoc_sdw_hw_params()`, `asoc_sdw_hw_free()`, and `asoc_sdw_shutdown()`.
- Topology helpers: `asoc_sdw_get_codec_name()`, `asoc_sdw_init_dai_link()`, `asoc_sdw_count_sdw_endpoints()`, and `asoc_sdw_parse_sdw_endpoints()`.

## Control Flow
Endpoint parsing walks ACPI SoundWire links, finds codec metadata, adds aux devices, applies sidecar hooks, filters endpoints through quirks or SDCA function discovery, groups aggregated endpoints, and fills `asoc_sdw_endpoint`/`asoc_sdw_dailink` records. Runtime init walks codec DAIs, finds codec metadata from the SoundWire slave ID, adds controls/widgets for the first codec DAI, calls per-DAI runtime init once, and appends speaker component names.

Stream wrappers fetch the SoundWire stream from the first CPU DAI and map ALSA lifecycle calls to SoundWire prepare/enable/disable/deprepare/shutdown. `asoc_sdw_hw_params()` assigns channel masks for playback duplication or capture aggregation.

## Dependencies
Depends on Linux SoundWire device/type APIs, SDCA function definitions, and all codec-specific helper symbols included in `codec_info_list`. It also relies on ASoC card, DAPM, DAI-link, PCM, and ACPI machine structures.

## Integration Points
This file is the binding layer between ACPI-discovered SoundWire endpoints and ASoC card/DAI-link construction. It dispatches into the other listed `soc_sdw_*` helper files and uses core card/component behavior from `soc-card.c` and `soc-component.c`.

## Risks
`codec_info_list` contains runtime mutable flags such as `rtd_init_done`, so cleanup must reset them. Endpoint filtering mutates `*num_devs`; quirk and SDCA data disagreements can drop endpoints. Codec-name generation must match actual SoundWire device names, especially for duplicate devices and component-name overrides.

## Test/Build Signals
Build verifies all codec helper references and namespace exports. Runtime signals include correct endpoint counts, DAI-link creation, no invalid endpoint/dailink errors, proper SoundWire stream transitions, and cleanup through `asoc_sdw_mc_dailink_exit_loop()`.
