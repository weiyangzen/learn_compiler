# Research: sources/linux/sound/soc/generic/audio-graph-card2-custom-sample.c

## Purpose
This file is a sample platform driver showing how a board-specific audio-graph-card2 user can wrap the generic parser while keeping private state, custom hooks, and custom DAI link operations. It is not a full machine driver policy implementation; it demonstrates extension points around `audio_graph2_parse_of()`.

## Important APIs/Data Structures
The local `struct custom_priv` embeds `struct simple_util_priv`, and `simple_to_custom()` recovers the outer structure from generic private data. `struct graph2_custom_hooks custom_hooks` supplies pre-parse, post-parse, and per-link callbacks. `custom_ops` reuses `simple_util_shutdown()` and `simple_util_hw_params()` while replacing startup with `custom_startup()`.

## Control Flow
`custom_probe()` allocates `custom_priv`, points `simple_priv->ops` at `custom_ops`, sets a short card name, then calls `audio_graph2_parse_of()`. The parser invokes `custom_hook_pre()` before parsing and `custom_hook_post()` after parsing. The post hook replaces `card->probe` with `custom_card_probe()`, which sets sample private data and delegates to `graph_util_card_probe()`.

## Dependencies
The driver depends on `sound/graph_card.h`, the generic simple-card utility lifetime model, platform driver registration, OF matching, and ASoC card registration performed inside `audio_graph2_parse_of()`.

## Integration Points
The compatible string is `audio-graph-card2-custom-sample`. Link parsing is integrated by forwarding normal, DPCM, and codec-to-codec callbacks to `audio_graph2_link_normal()`, `audio_graph2_link_dpcm()`, and `audio_graph2_link_c2c()` after logging.

## Risks
The file is intentionally illustrative, so real users must replace sample parameters and logs with meaningful policy. Overriding `card->probe` in the post hook is powerful but can bypass default jack setup if the replacement does not delegate correctly.

## Test/Build Signals
Build coverage comes from compiling the generic ASoC module that includes this sample. Runtime signals are `dev_info()` messages from hooks, startup, and card probe when a matching DT node is instantiated.
