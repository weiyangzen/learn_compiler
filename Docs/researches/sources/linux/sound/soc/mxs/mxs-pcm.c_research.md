# Research: sources/linux/sound/soc/mxs/mxs-pcm.c

## Purpose
This file provides the MXS ASoC PCM platform registration helper backed by generic dmaengine PCM.

## Important APIs/data structures
`snd_mxs_hardware` defines mmap, pause/resume, interleaved, and half-duplex PCM constraints with 64 KiB maximum buffers. `mxs_dmaengine_pcm_config` references that hardware profile and preallocates 64 KiB. The exported API is `mxs_pcm_platform_register()`.

## Control flow
Consumers call `mxs_pcm_platform_register(dev)`, which invokes `devm_snd_dmaengine_pcm_register()` with `SND_DMAENGINE_PCM_FLAG_HALF_DUPLEX`.

## Dependencies
The file depends on ASoC core, PCM core, dmaengine PCM helpers, and the local `mxs-pcm.h` declaration.

## Integration points
`mxs-saif.c` calls this helper during SAIF platform probe after registering the DAI component.

## Risks
The half-duplex flag matches SAIF hardware assumptions; full-duplex users would need a different PCM policy. Small period/buffer constraints may not fit every userspace latency configuration.

## Test/build signals
Build should export `mxs_pcm_platform_register`. Runtime validation is successful SAIF probe and creation of dmaengine-backed PCM devices with the declared period and buffer limits.
