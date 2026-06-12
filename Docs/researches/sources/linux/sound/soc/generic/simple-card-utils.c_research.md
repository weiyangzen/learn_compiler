# Research: sources/linux/sound/soc/generic/simple-card-utils.c

## Purpose
This file provides shared utility code for simple-card and graph-card machine drivers. It centralizes DT parsing, DAI link allocation, clock/TDM setup, DPCM fixups, jack initialization, routing/widgets parsing, and graph DAI resolution.

## Important APIs/Data Structures
Important exported APIs include `simple_util_init_priv()`, `simple_util_parse_clk()`, `simple_util_startup()`, `simple_util_shutdown()`, `simple_util_hw_params()`, `simple_util_be_hw_params_fixup()`, `simple_util_dai_init()`, and `graph_util_parse_dai()`. Core data structures are `struct simple_util_priv`, `struct simple_dai_props`, `struct simple_util_dai`, `struct simple_util_data`, and `struct link_info`.

## Control Flow
Card drivers first count links and component cardinality, then call `simple_util_init_priv()` to allocate packed arrays for DAI links, DAI props, DAI descriptors, link components, and optional codec configuration. Runtime startup enables clocks and applies fixed-sysclk constraints. `hw_params` sets MCLK rates, sysclk, and TDM slots. DAI init applies static sysclk/TDM and auto-creates codec-to-codec params when all runtime components are codecs.

## Dependencies
The utilities depend on OF, OF graph, ASoC core helpers, jack GPIO helpers, common clock APIs, PCM parameter helpers, and managed device allocation.

## Integration Points
Simple-card, audio-graph-card, and audio-graph-card2 use these helpers to share parsing behavior. DT properties include `convert-rate`, `convert-channels`, `convert-sample-format`, `mclk-fs`, `routing`, `widgets`, `pin-switches`, GPIO jack properties, TDM properties, and graph endpoint metadata.

## Risks
Reference ownership is delicate because parsed OF nodes are stored in DAI link components and later released by `simple_util_clean_reference()`. Fixed sysclk conflicts, invalid TDM width maps, unsupported trigger order arrays, and missing DAI lookup data cause parse or runtime failures.

## Test/Build Signals
Build signals are exported-symbol users linking cleanly. Runtime signals include successful card registration, jack creation, no leaked OF references on remove, correct MCLK constraints, and expected BE fixups for converted DPCM paths.
