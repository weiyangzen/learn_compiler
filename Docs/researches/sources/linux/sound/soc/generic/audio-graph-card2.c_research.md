# Research: sources/linux/sound/soc/generic/audio-graph-card2.c

## Purpose
This driver implements the `audio-graph-card2` generic ASoC machine card. It parses OF graph links into ASoC DAI links for normal CPU-codec links, DPCM front/back ends, codec-to-codec links, and multi-CPU or multi-codec topologies.

## Important APIs/Data Structures
`enum graph_type` distinguishes normal, DPCM, codec-to-codec, and internal multi nodes. `struct link_info` drives the two-pass allocation model shared with simple-card utilities. `struct graph2_custom_hooks` allows external wrappers to override pre/post parse and per-link handling. Key exported APIs are `audio_graph2_parse_of()`, `audio_graph2_link_normal()`, `audio_graph2_link_dpcm()`, and `audio_graph2_link_c2c()`.

## Control Flow
Probe allocates `simple_util_priv` and calls `audio_graph2_parse_of()`. Parsing first iterates the `links` phandle list with `graph_count()` to size CPUs, codecs, and platforms. It allocates arrays through `simple_util_init_priv()`, parses widgets, routing, optional PA GPIO, and then iterates links again with `graph_link()`. Each link resolves graph endpoints, parses DAIs, clocks, TDM, formats, direction, trigger order, and `mclk-fs`, then registers the card.

## Dependencies
The file depends on OF graph helpers, ASoC DAI format helpers, GPIO descriptors, simple-card utilities, graph-card utilities, managed allocation, and `devm_snd_soc_register_card()`.

## Integration Points
Device tree integration is through compatible `audio-graph-card2`, a `links` property, optional `multi`, `dpcm`, and `codec2codec` nodes, `routing`, `widgets`, `aux-devs`, and graph endpoint properties. Custom sample drivers can call `audio_graph2_parse_of()` with hooks.

## Risks
Multi-link parsing depends on graph node shape, `ports@0` naming, and endpoint ordering rules; malformed N:M channel maps return `-EINVAL`. Clock and DAI format precedence spans endpoints, ports, ports containers, and link nodes, so DT overrides can be subtle. Codec-to-codec default parameters are basic unless DT provides a rate.

## Test/Build Signals
Useful build signals include successful module compilation and symbol export resolution for graph-card users. Runtime validation should check card registration, generated DAI link names, DPCM FE/BE flags, multi-channel maps, and parse errors reported through `dev_err_probe()`.
