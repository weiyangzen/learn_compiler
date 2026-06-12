# Research: sources/linux/sound/soc/intel/atom/sst-mfld-platform.h

## Purpose
This header defines the interface between the Atom ASoC platform layer and the SST DSP core. It provides stream runtime structures, DSP operation tables, compressed operation tables, platform driver constants, and prototypes shared by PCM, compress, and control code.

## Important APIs/Data Structures
- `struct pcm_stream_info` stores stream ID, callback argument, period callback, buffer pointer, PCM delay, and sample rate.
- `enum sst_drv_status` tracks platform-side stream state.
- `struct compress_sst_ops` and `struct sst_ops` define callback contracts implemented by the SST core and consumed by the ASoC platform.
- `struct sst_runtime_stream` stores per-PCM/compress runtime state and operation pointers.
- `struct sst_device` is the registered DSP endpoint behind the global `sst`.
- `struct sst_data` is platform component private data, including stream map platform data, byte-stream buffer, mutex, card pointer, and SSP command cache.
- Public prototypes include DSP registration, stream parameter filling, DPCM control init, gain/SSP/VB timer helpers, and status setter.

## Control Flow
The header has no executable control flow. It enables runtime flow where the SST core registers a `sst_device`, the ASoC PCM/compress layers call the function tables, and control code sends byte-stream IPCs through `sst->ops`.

## Dependencies
It includes `sst-mfld-dsp.h` for firmware structures and `sst-atom-controls.h` for SSP command formats. It relies on ASoC and ALSA types included by consumers.

## Integration Points
`sst-mfld-platform-pcm.c` owns `sst_register_dsp()`, `sst_unregister_dsp()`, `sst_fill_stream_params()`, and most `sst_ops` usage. `sst-mfld-platform-compress.c` uses `compress_sst_ops`. `sst-atom-controls.c` uses `struct sst_data` and helper prototypes. `sst_drv_interface.c` constructs the `sst_device` implementation.

## Risks
The global `extern struct sst_device *sst` is a central coupling point and not multi-instance safe. Operation callbacks are raw function pointers with limited null checks in callers. The shared structures combine PCM and compress concerns, so ABI or lifetime changes can affect multiple layers.

## Test/Build Signals
Compilation of Atom platform, compress, controls, and SST core validates the header contract. Runtime validation is visible through successful DSP registration, PCM/compress open/close, byte-stream controls, and SSP routing commands.
