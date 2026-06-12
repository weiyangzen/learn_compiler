# Research: sources/linux/sound/soc/soc-generic-dmaengine-pcm.c

## Purpose
`soc-generic-dmaengine-pcm.c` provides the generic ASoC component wrapper around ALSA's dmaengine PCM helpers. It registers a synthetic `SND_DMAENGINE_PCM_DRV_NAME` component, discovers or requests DMA channels, derives runtime PCM hardware constraints from DMA and DAI metadata, and forwards PCM lifecycle callbacks to the lower dmaengine PCM library.

## Important APIs/Data Structures
- `snd_dmaengine_pcm_prepare_slave_config()` is the exported default `prepare_slave_config` callback. It converts ALSA `hw_params` into `struct dma_slave_config` and fills DAI-specific DMA fields from `struct snd_dmaengine_dai_dma_data`.
- `snd_dmaengine_pcm_register()` and `snd_dmaengine_pcm_unregister()` are the exported platform-facing registration and teardown APIs.
- `struct dmaengine_pcm` stores the embedded ASoC component, the `struct snd_dmaengine_pcm_config`, per-stream `struct dma_chan *`, and quirk flags.
- `dmaengine_pcm_component` and `dmaengine_pcm_component_process` provide component callbacks for open, close, hw_params, trigger, pointer, pcm_new, sync_stop, and optional copy processing.
- `prealloc_buffer_size_kbytes` is a module parameter used when the config does not provide a preallocation size.

## Control Flow
Registration allocates `struct dmaengine_pcm`, installs the default config if needed, requests DMA channels from firmware data through `dmaengine_pcm_request_chan_of()`, initializes an ASoC component, and adds it to the ASoC component list. If the config supplies a `process` callback, the component uses the variant with `.copy`.

At PCM creation time, `dmaengine_pcm_new()` ensures each active stream has a DMA channel, optionally requests compatibility channels, configures managed DMA buffers, probes DMA residue capability, and fills an empty PCM name from its ID. Open-time setup derives runtime hardware constraints either from `config->pcm_hardware` or from the CPU DAI DMA data, DMA max segment size, FIFO size, and DMA channel capabilities. `hw_params` invokes the configured slave-config callback and applies the resulting config with `dmaengine_slave_config()`.

Pointer reporting chooses the normal dmaengine pointer path when residue reporting is available and falls back to period counting when the DMA device only reports descriptor-level residue or capabilities cannot be read. The optional copy path copies playback data into the DMA buffer, calls the platform `process` hook, and copies capture data back to userspace.

## Dependencies
- ALSA PCM and ASoC component/runtime APIs.
- ALSA dmaengine PCM helper APIs such as `snd_dmaengine_pcm_open()`, `snd_dmaengine_pcm_trigger()`, and `snd_dmaengine_pcm_pointer()`.
- Linux DMA engine APIs for channel request, slave config, capabilities, release, and DMA device metadata.
- Device tree channel lookup through `dma_request_chan()` when firmware data is available.

## Integration Points
- CPU DAI drivers provide `struct snd_dmaengine_dai_dma_data`, including filter data, maxburst, FIFO size, and address information.
- Platform drivers call `snd_dmaengine_pcm_register()` with optional config hooks, channel names, `pcm_hardware`, `dma_dev`, and process callbacks.
- ASoC PCM core calls the component callbacks during normal PCM open, hw_params, trigger, pointer, copy, and sync_stop paths.
- Half-duplex setups can share one channel across playback and capture using `SND_DMAENGINE_PCM_FLAG_HALF_DUPLEX`.

## Risks
- Multiple CPU DAIs are rejected in several paths; links using `num_cpus > 1` cannot rely on this generic helper.
- Missing DMA channels are tolerated at early request time for single-direction devices but become hard failures in `pcm_new()` for active substreams.
- Residue capability fallback changes pointer behavior and sets `SNDRV_PCM_INFO_BATCH`, which affects userspace timing assumptions.
- The compatibility channel request path depends on legacy filter data and can mask device-tree modeling issues.
- Optional copy processing assumes a valid runtime DMA buffer layout and channel indexing.

## Test/Build Signals
- Build coverage should include this file with and without `CONFIG_DEBUG_FS`, device tree DMA channels, compatibility-channel users, and half-duplex flags.
- Runtime success is visible through component registration under `SND_DMAENGINE_PCM_DRV_NAME`, successful channel acquisition, and working PCM open/hw_params/trigger callbacks.
- Useful failure signals include `Missing dma channel for stream`, multi-CPU rejection messages, and DMA capability warnings that force period-counting mode.
