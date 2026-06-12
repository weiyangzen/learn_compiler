# Research: sources/linux/sound/soc/intel/atom/sst-mfld-platform-pcm.c

## Purpose
This file is the ASoC platform/CPU DAI driver for Intel Atom SST PCM, compress, and backend SSP links. It owns the global SST DSP registration pointer, stream mapping for DPCM frontends, PCM hardware constraints, DAI operations, component callbacks, and system sleep coordination.

## Important APIs/Data Structures
- `sst_register_dsp()` and `sst_unregister_dsp()` export the single global `struct sst_device *sst` bridge used by platform and control code.
- `sst_platform_dai[]` declares media, deepbuffer, compress, and SSP backend CPU DAIs.
- `dpcm_strm_map[]` maps PCM/compress device/direction to firmware pipe IDs and tasks.
- `sst_fill_stream_params()` fills shared `snd_sst_params` for PCM and compress users.
- PCM flow helpers include `sst_media_open()`, `sst_media_prepare()`, `sst_soc_trigger()`, `sst_soc_pointer()`, and `sst_soc_delay()`.
- BE helpers call `sst_handle_vb_timer()`, `sst_fill_ssp_defaults()`, `sst_fill_ssp_config()`, `sst_fill_ssp_slot()`, and `send_ssp_cmd()`.

## Control Flow
The platform probe allocates `sst_data` and stream-map platform data, then registers the component and DAIs. PCM open allocates `sst_runtime_stream`, obtains the global DSP ops under `sst_lock`, powers the DSP, and sets hardware constraints. Prepare allocates a firmware stream on first use, initializes the period callback, and marks the ALSA stream ready. Trigger operations call lower SST start/drop/pause/resume callbacks and update local stream status. Pointer and delay read firmware timestamps through `stream_read_tstamp()`. Backend startup starts the VB timer and fills SSP defaults; hw_params enables SSP; shutdown disables SSP and the timer. Sleep prepare powers off active SSPs before card suspend, and complete restarts them before card resume.

## Dependencies
The file depends on ALSA PCM, ASoC component/DAI APIs, compressed audio ops from `sst-mfld-platform-compress.c`, command helpers from `sst-atom-controls.c`, and stream/IPC structures from `sst-mfld-platform.h`.

## Integration Points
The SST core calls `sst_register_dsp()` through `sst_register()` after firmware context initialization. Machine drivers bind to the DAIs declared here. `sst_dsp_init_v2_dpcm()` from the controls file is invoked in component probe to install DAPM controls and routes. Compress operations are plugged into the same component driver.

## Risks
A single global `sst` prevents multiple independent SST devices and requires careful module reference management. The PCM close path uses global `sst` after releasing the per-stream object assumptions. Stream IDs are predetermined by `dpcm_strm_map[]`, so mismatched device numbering breaks allocation. Fixed 800 KiB min/max buffer sizing is inflexible. BE activation logic depends on `snd_soc_dai_active()` counts and DAI names matching `send_ssp_cmd()` expectations.

## Test/Build Signals
Build signals include successful `snd_soc_register_component()` with `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM`. Runtime signals include registered DAIs, successful DSP registration, PCM prepare allocating stream IDs, working start/stop/pause/resume, advancing ALSA pointers, and SSP enable/disable commands during backend activation and suspend/resume.
