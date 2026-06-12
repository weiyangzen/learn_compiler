# Research: sources/linux/include/sound/simple_card_utils.h

## Purpose
This header declares shared helpers and state structures for simple-card and audio-graph-card style ASoC machine drivers. It centralizes DAI parsing, clock setup, TDM slot configuration, format conversion, jacks, routes, widgets, graph endpoints, and debug output.

## Important APIs and Data Structures
Key structures include `simple_util_tdm_width_map`, `simple_util_dai`, `simple_util_data`, `simple_util_jack`, `prop_nums`, `simple_util_priv`, and `link_info`. Macros map private state to `snd_soc_card`, DAI links, components, per-link props, and iteration over CPUs/codecs/platforms/configs. Public helpers parse DAI formats, TDM width maps, card names, clocks, routing, widgets, pin switches, conversion settings, graph endpoints, trigger order, and link direction. Runtime callbacks include `simple_util_startup()`, `simple_util_shutdown()`, `simple_util_hw_params()`, `simple_util_dai_init()`, and `simple_util_be_hw_params_fixup()`.

## Control Flow
Machine drivers allocate and initialize `simple_util_priv`, parse device-tree or graph data into per-link properties, canonicalize CPU/platform components, initialize jacks and auxiliary jacks, then register the resulting ASoC card. During PCM startup and hardware-parameter negotiation, the utility callbacks apply clock, conversion, TDM, and DAI initialization policy. Removal and reference cleanup release parsed device-node references and platform resources.

## Dependencies
The header depends on Linux clocks, GPIO descriptors through referenced structures, device tree nodes, platform devices, and the ASoC core. It also uses ASoC jack, DAI link, codec configuration, PCM, and trigger-order types.

## Integration Points
It is shared by the simple-card and graph-card families so they can produce consistent `snd_soc_card`, `snd_soc_dai_link`, and DAI component arrays. It connects DT properties such as routing, widgets, TDM slots, conversion rate/channels/sample format, and jack definitions with ASoC runtime callbacks.

## Risks
Most macros perform direct pointer arithmetic on allocated arrays; counts in `prop_nums`, `link_info`, and card link counts must stay synchronized. `SNDRV_MAX_LINKS` bounds link-info storage but does not validate parser input by itself. Clock ordering, conversion settings, and DPCM flags can change runtime stream negotiation, so invalid DT data can cause late PCM failures.

## Test and Build Signals
Build signals include simple-card and audio-graph-card drivers compiling with and without `DEBUG`. Runtime signals include successful DT parsing, valid DAI link names, correct clock and TDM setup, jack/routing/widget creation, expected debug output in debug builds, and clean reference cleanup on remove or probe failure.
