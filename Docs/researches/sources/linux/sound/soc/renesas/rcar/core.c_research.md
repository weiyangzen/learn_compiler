# Research: sources/linux/sound/soc/renesas/rcar/core.c

## Purpose
`core.c` is the central R-Car ASoC platform driver. It owns module lifecycle dispatch, DAI parsing and registration, PCM callbacks, runtime constraints, DPCM conversion metadata, kcontrol helpers, suspend/resume clock handling, and the top-level platform probe/remove flow.

## Important APIs/Data Structures
- `struct rsnd_priv`, `struct rsnd_dai`, `struct rsnd_dai_stream`, `struct rsnd_mod`, and `struct rsnd_mod_ops` are the central driver model.
- `rsnd_dai_call()` walks modules in playback/capture-specific order and invokes callbacks with status-count protection.
- `rsnd_dai_connect()` places modules in a stream by `enum rsnd_mod_type`.
- `rsnd_soc_dai_ops` provides ASoC DAI callbacks for startup, shutdown, trigger, prepare, set_fmt, set_tdm_slot, and pcm_new.
- `rsnd_soc_component` provides component callbacks for hw_params, hw_free, pointer, and debugfs probe.
- `rsnd_kctrl_new()` and related helpers implement shared ALSA mixer control registration.

## Control Flow
Platform probe allocates `rsnd_priv`, records the generation flag, initializes all subsystem probes in order, parses DAI topology, probes each playback/capture stream with DMA-to-PIO fallback, registers one or more ASoC components, and enables runtime PM. DAI parsing supports legacy `rcar_sound,dai` nodes and audio-graph endpoints, then connects SSI, SSIU, SRC, CTU, MIX, DVC, and derived CMD modules. PCM startup initializes stream state and constraints; prepare runs module `.prepare`; trigger start runs `.init`, `.start`, and IRQ enable; trigger stop disables IRQ, stops, and quits modules; shutdown runs cleanup and drops the substream pointer. Component hw_params records DPCM-converted rate/channel values before dispatching module `.hw_params`.

## Dependencies
Core depends on Linux platform, device tree, PM runtime, ASoC, and PCM APIs, plus every local module probe/remove function declared in `rsnd.h`. It relies on ADG/SSI clock query for hardware constraints and on `gen.c` for register access through module callbacks.

## Integration Points
Every listed `rsnd_mod_ops` implementation is integrated through `rsnd_dai_call()`. SSI, SSIU, SRC, CTU, MIX, DVC, CMD, DMA, ADG, and debugfs all plug into core callbacks or probe ordering. Sound-card drivers interact through ASoC DAI/component operations, DPCM BE fixups, TDM slot settings, and mixer controls registered by module-specific `pcm_new` callbacks.

## Risks
Callback ordering and status accounting are subtle; adding a module type or changing playback/capture order can break start/stop symmetry. DMA fallback rewires streams by disconnecting all modules except SSI, so modules must tolerate probe/remove repetition. Device-tree node numbering is assumed sequential up to 64 except for fixed-index adjustment. DPCM conversion logic partially clamps rates but contains noted limitations around SRC max rates. Shared static buffers in `rsnd_mod_name()` must be used immediately.

## Test/Build Signals
Build signals include successful registration of all module probes and no missing prototypes/enums. Runtime signals include platform probe success, ASoC component/DAI registration, correct playback/capture stream names, working hw_params and trigger transitions, DMA fallback to PIO when DMA is unavailable, and clean remove paths. Tests should cover legacy and graph DT topology, TDM slots, pin sharing symmetric rate, DPCM rate/channel conversion, suspend/resume ADG clock cycling, and kcontrol registration without duplicates.
