# Research: sources/linux/sound/soc/soc-compress.c

## Purpose
This file implements ASoC compressed-audio device creation and operations for both normal compressed links and dynamic front-end compressed links in DPCM topologies.

## Important APIs/Data Structures
- `soc_compr_ops` is the standard `snd_compr_ops` table.
- `soc_compr_dyn_ops` is the dynamic/front-end `snd_compr_ops` table.
- Open/free helpers coordinate component, DAI, link, DAPM, DPCM, and runtime-PM state.
- `snd_soc_new_compress()` creates and registers the ALSA compressed device and is exported.

## Control Flow
Normal open gets component runtime PM, starts the CPU DAI compressed path, opens components, starts link ops, and activates the runtime. Normal free reverses this through `soc_compr_clean()`. Dynamic FE open builds DPCM paths, starts BE DAIs, opens FE components/link ops, records DPCM state, and activates the FE. Dynamic free shuts down BE paths, marks DPCM links free, stops DAPM streams, disconnects BEs, and shuts down FE operations.

Trigger, set-params, get-params, ack, pointer, and metadata calls dispatch to CPU DAI, component, link, DAPM, and BE operations in the order required for normal or FE links. `snd_soc_new_compress()` rejects multi-CPU or multi-codec links, ensures exactly one direction, allocates operation storage, creates dynamic PCM backing when needed, optionally installs component copy support, and calls `snd_compress_new()`.

## Dependencies
Depends on ALSA compress core, ASoC DPCM/link/DAI/component helpers, delayed work, runtime PM through component helpers, and DAPM stream events.

## Integration Points
This file consumes compressed component wrappers from `soc-component.c` and DAI/link helpers from the broader ASoC core. It populates `rtd->compr`, `rtd->pcm`, `rtd->fe_compr`, and delayed close behavior for runtime integration.

## Risks
Compressed devices are limited to one CPU DAI and one codec DAI. FE setup requires machine-driver BE fixups because it zeroes BE hw_params before preparing BEs. Error paths are layered and depend on rollback-aware component/DAI/link cleanup. Direction detection rejects full-duplex compressed links.

## Test/Build Signals
Build validates compress-core and DPCM symbols. Runtime signals include successful compressed device creation, correct FE/BE DPCM state transitions, DAPM stream start/stop events, and no `Compress ASoC` direction or creation errors.
