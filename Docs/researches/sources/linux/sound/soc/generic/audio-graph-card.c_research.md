# Research: sources/linux/sound/soc/generic/audio-graph-card.c

## Purpose
`audio-graph-card.c` implements the generic OF graph based ASoC sound card. It parses CPU/codec endpoints listed in `dais`, builds normal or DPCM DAI links, handles conversion properties, card widgets/routes/name, optional PA GPIO control, and registers the card.

## Important APIs/Data Structures
- Exported `audio_graph_parse_of()` performs full card parsing and registration for callers with a prepared `simple_util_priv`.
- `graph_ops` delegates startup/shutdown/hw_params to simple-card utility helpers.
- `graph_dai_link_of()` builds normal CPU-codec links.
- `graph_dai_link_of_dpcm()` builds CPU-dummy FE links and dummy-codec BE links.
- `graph_for_each_link()` and helpers count and then instantiate links in CPU-first, codec-second order.
- `graph_outdrv_event()` toggles optional `pa` GPIO for the `"Amplifier"` DAPM widget.

## Control Flow
Probe allocates `simple_util_priv`, attaches an amplifier widget and graph card probe hook, enables selectable DPCM for `"audio-graph-scu-card"`, then calls `audio_graph_parse_of()`. Parsing first counts links by walking each CPU port listed in `dais`, visiting graph endpoints, checking remote codec ports and conversion properties to choose normal versus DPCM topology. It initializes private arrays, gets optional PA GPIO, parses widgets/routes, walks the graph again to populate each link, parses the card name, sets driver data, emits debug info, and registers the card. Link initialization parses DAI format, direction flags, `mclk-fs`, trigger order, clocks, TDM settings, and optional codec prefixes.

## Dependencies
- Depends on OF graph bindings, `sound/graph_card.h`, simple-card utility helpers, GPIO descriptors, and ASoC DPCM support.
- Compatible strings are `"audio-graph-card"` and `"audio-graph-scu-card"`.

## Integration Points
- Provides a reusable exported parser for other graph-card wrappers.
- Integrates with simple-card utility data structures and ASoC DAPM routing.
- Uses graph endpoint remote links to bind arbitrary CPU and codec DAIs without board-specific machine code.

## Risks
- Graph parsing depends on correct `dais` phandles and remote endpoint topology; malformed graphs can produce zero links or incorrect DPCM splitting.
- DPCM detection changes behavior based on codec port endpoint count or conversion properties, which can surprise DT authors.
- There is a duplicated `graph_util_parse_trigger_order()` call for `port_cpu`, likely intended to include `port_codec`.
- Component chaining logic depends on `soc_component_is_pcm()` finding registered DAIs during parsing.

## Test/Build Signals
- Build requires `CONFIG_OF`, `SND_SIMPLE_CARD_UTILS`, and ASoC graph-card support.
- Runtime signals include successful card registration, correct normal/DPCM link counts, PA GPIO toggling on DAPM events, and expected debug info.
- Tests should cover single CPU-codec links, multi-endpoint DPCM graphs, conversion properties, pluggable codec endpoints, `audio-graph-scu-card`, and invalid graph topologies.
