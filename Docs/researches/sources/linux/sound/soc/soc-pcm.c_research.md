# Research: sources/linux/sound/soc/soc-pcm.c

## Purpose
`soc-pcm.c` is the main ASoC PCM runtime implementation. It creates ALSA PCM devices for DAI links, implements normal PCM operations, implements DPCM frontend/backend routing and lifecycle management, applies DAI/component hardware constraints, and coordinates DAPM stream events.

## Important APIs/Data Structures
- `soc_new_pcm()` creates the ALSA PCM object for an `snd_soc_pcm_runtime`, chooses normal or DPCM ops, and installs component-provided optional ops.
- Normal PCM ops include `soc_pcm_open()`, `soc_pcm_hw_params()`, `soc_pcm_prepare()`, `soc_pcm_trigger()`, `soc_pcm_hw_free()`, `soc_pcm_close()`, and `soc_pcm_pointer()`.
- DPCM frontend ops include `dpcm_fe_dai_open()`, `dpcm_fe_dai_hw_params()`, `dpcm_fe_dai_prepare()`, `dpcm_fe_dai_trigger()`, `dpcm_fe_dai_hw_free()`, and `dpcm_fe_dai_close()`.
- Backend helpers include `dpcm_be_dai_startup()`, `dpcm_be_dai_hw_params()`, `dpcm_be_dai_prepare()`, `dpcm_be_dai_trigger()`, `dpcm_be_dai_hw_free()`, and shutdown helpers.
- `struct snd_soc_dpcm` links one FE runtime to one BE runtime for a stream and tracks link state plus optional debugfs state.
- Exported helpers include `snd_soc_runtime_action()`, `snd_soc_runtime_calc_hw()`, `widget_in_list()`, `dpcm_end_walk_at_be()`, `snd_soc_dpcm_runtime_update()`, and `snd_soc_dpcm_get_substream()`.

## Control Flow
PCM creation first determines playback and capture availability from DAI stream capabilities, `playback_only`, `capture_only`, codec-to-codec mode, and DPCM restrictions. It creates an internal PCM for no-pcm or codec-to-codec links and a normal ALSA PCM otherwise. Dynamic links receive DPCM FE ops; static links receive normal PCM ops. Component callbacks enable optional ioctl, sync_stop, copy, page, mmap, and ack operations.

Normal open powers components, opens components, calls link startup, starts each DAI, calculates compatible hardware capabilities from CPU and codec DAIs, applies symmetry and MSB constraints, and activates runtime usage. `hw_params` validates symmetry, calls link hw_params, configures codec DAIs then CPU DAIs, handles TDM channel masks and channel maps, updates DAPM DAI parameters, and calls component hw_params. Prepare runs link, component, and DAI prepare, starts DAPM stream state, and unmutes DAIs not controlled at trigger time. Trigger orders link/component/DAI callbacks according to link or component trigger-order settings and rolls back failed start commands with the matching stop command. Hw_free and close reverse the lifecycle and clear stored DAI parameters when streams become inactive.

DPCM open discovers active DAPM paths from FE CPU DAI widgets to BE DAI widgets, creates FE/BE links, refuses to start without an enabled backend, starts new BEs, then opens the FE and merges FE and optional BE runtime constraints. DPCM hw_params, prepare, trigger, hw_free, and close progress FE and BE state machines while respecting shared BE users. Runtime DAPM changes call `snd_soc_dpcm_runtime_update()`, which prunes old paths first, starts new paths second, and disconnects freed links.

## Dependencies
- ALSA PCM core for PCM creation, substream ops, hardware constraints, trigger commands, and runtime delay.
- ASoC DAI, component, card, DAPM, DPCM, and link helper APIs.
- `soc-link.c` wrappers for machine link callbacks.
- Debugfs for optional DPCM state reporting.
- Pinctrl and runtime PM helpers for component power-state transitions.

## Integration Points
- Card registration invokes `soc_new_pcm()` for each runtime.
- DAPM route changes invoke `snd_soc_dpcm_runtime_update()` to rewire FE-to-BE paths.
- Component drivers participate through open, hw_params, prepare, trigger, pointer, delay, hw_free, close, and optional mmap/copy/page/ioctl/ack/sync_stop callbacks.
- Machine drivers influence behavior through DAI link flags, trigger ordering, symmetry settings, DPCM merge settings, backend fixups, and stream constraints.

## Risks
- DPCM state transitions are shared across multiple FEs and BEs; user counts, pause/start counters, and runtime_update flags must remain balanced.
- Several paths reject DPCM frontend multi-CPU links, so dynamic links with `num_cpus > 1` are unsupported here.
- Trigger handling must coordinate stream locks, pending triggers, rollback, and FE/BE ordering.
- Hardware constraint merging can overconstrain streams when CPU/codec capability data or channel maps are wrong.
- DAPM path discovery is required before DPCM startup; missing mixer routing or UCM setup produces no-backend failures.
- As present in this source, duplicated declarations or duplicate conditional lines appear in a few functions and should be treated as review signals during build validation.

## Test/Build Signals
- Build coverage should include normal PCM, no-pcm backends, dynamic DPCM frontends, codec-to-codec links, debugfs-enabled builds, and component optional ops.
- Runtime success signals include PCM registration logs, open/hw_params/prepare/trigger sequencing, DAPM stream events, and DPCM debugfs state for dynamic links.
- Failure signals include no matching rates/formats/channels, no backend DAIs enabled, multi-CPU DPCM rejection, too many BE users, and FE state mismatch during runtime updates.
