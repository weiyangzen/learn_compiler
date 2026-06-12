# Research: sources/linux/sound/soc/sof/sof-audio.h

## Purpose
Defines the main SOF audio topology, PCM, widget, route, DAI, control, and IPC operation contracts used by SOF audio core files.

## Important APIs/Data Structures
Defines `struct sof_ipc_pcm_ops`, topology control/widget/topology ops, token metadata, `struct snd_sof_pcm_stream`, `struct snd_sof_pcm`, `struct snd_sof_control`, `struct snd_sof_dai_link`, `struct snd_sof_widget`, `struct snd_sof_pipeline`, `struct snd_sof_route`, and `struct snd_sof_dai`. Also declares control, topology, stream, lookup, widget-list, PCM, and DAI helper APIs.

## Control Flow
No direct runtime flow except small volume mapping helpers and `snd_sof_find_spcm_dai()`. The header defines callback tables that runtime code dispatches through.

## Dependencies
Depends on ASoC, ALSA control/PCM, SOF stream/control/DAI/topology UAPI headers, workqueues, and SOF private device state.

## Integration Points
Included by most SOF audio, topology, PCM, IPC, platform, and client code. It is the shared contract between topology parsing, PCM runtime, IPC-specific implementations, and platform drivers.

## Risks
Structure layout is widely shared; changing fields affects topology parsing and runtime code. IPC ops are optional in places, so callers must handle NULL carefully. The visible snapshot shows a duplicated `enum sof_tokens` line, which should be treated as a compile-risk signal.

## Test/Build Signals
Broad SOF compile coverage is the main build signal. Runtime validation includes topology load, control IO, widget setup, PCM lifecycle, DAI link fixups, and IPC3/IPC4 operation dispatch.
