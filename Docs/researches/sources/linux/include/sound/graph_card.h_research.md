# Research: sources/linux/include/sound/graph_card.h

## Purpose
This header declares ASoC audio graph card parsing helpers. It provides the public interface for parsing device-tree audio graph links into simple-card utility data, including a second-generation parser with customization hooks.

## Important APIs/Data Structures
`GRAPH2_CUSTOM` is a callback type taking `struct simple_util_priv`, a link device node, and link info. `struct graph2_custom_hooks` provides optional pre/post hooks and custom handlers for normal, DPCM, and codec-to-codec links. Exported functions are `audio_graph_parse_of()`, `audio_graph2_parse_of()`, and helper link builders `audio_graph2_link_normal()`, `audio_graph2_link_dpcm()`, and `audio_graph2_link_c2c()`.

## Control Flow
Typical flow is: machine driver calls graph parser with private simple-card state and device, parser walks device-tree graph links, optional pre hook runs, each link is parsed by default or custom normal/DPCM/C2C callbacks, then optional post hook runs.

## Dependencies
The header includes `<sound/simple_card_utils.h>` and relies on OF device nodes, devices, and link-info structures provided by the simple-card utility layer.

## Integration Points
ASoC graph-card machine drivers use these functions to convert device-tree audio graph descriptions into DAI links. Custom hooks let variants override link construction while sharing common graph parsing.

## Risks
Parser callbacks operate on firmware graph topology; malformed device trees or inconsistent custom hook behavior can produce missing or wrong DAI links. Hook implementers must preserve simple-card utility invariants for link numbering and private state.

## Test/Build Signals
Build signal is successful graph-card machine driver compilation. Runtime signals include successful probe from device tree, expected number and type of DAI links, working normal/DPCM/C2C audio routes, and clean error handling for invalid graph nodes.
