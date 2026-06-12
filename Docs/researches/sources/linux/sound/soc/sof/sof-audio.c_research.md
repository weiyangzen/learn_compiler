# Research: sources/linux/sound/soc/sof/sof-audio.c

## Purpose
Implements SOF audio topology runtime management: widget setup/free, route setup/free status, DAPM graph walking, pipeline completion, D0i3 stream checks, and lookup helpers for PCM, widgets, and DAIs.

## Important APIs/Data Structures
Exports `sof_widget_setup()`, `sof_widget_free()`, `sof_route_setup()`, widget-list prepare/setup/free helpers, stream suspend checks, PCM/widget/DAI finders, and DAI parameter accessors. Uses `struct snd_sof_widget`, `struct snd_sof_route`, `struct snd_sof_pipeline`, `struct snd_sof_pcm`, and IPC topology ops.

## Control Flow
Widget setup increments use counts, recursively sets up dynamic scheduler widgets, powers DSP cores for scheduler widgets, sends IPC widget setup, DAI config, and kcontrol restore. Free reverses this, resets route state, frees DAI config, frees widget IPC state, and releases cores. Widget-list operations walk DAPM paths by playback/capture direction, prepare widgets, set them up, establish routes, complete pipelines, and clean up on failure.

## Dependencies
Depends on ASoC DAPM graph APIs, SOF IPC topology ops, DSP core get/put, tracepoints, and topology-populated lists on `sdev`.

## Integration Points
`pcm.c` calls these during hw_params/prepare/hw_free. Topology parsers populate the lists and private data consumed here. PM uses D0i3 stream helpers.

## Risks
Graph walking must avoid virtual widgets, aggregated DAIs, cycles, and direction-mismatched loopback routes. Use-count and core-ref mismatches can leak DSP resources. The visible snapshot contains a duplicated opening brace in `sof_route_setup()`, a build-risk signal to verify.

## Test/Build Signals
Validate playback and capture graph setup, loopback/cross-direction routes, dynamic and static pipelines, DAI config/free, kcontrol restore, route rollback, and D0i3-compatible stream detection.
