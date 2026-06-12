# Research: sources/linux/sound/soc/intel/atom/sst/sst_drv_interface.c

## Purpose
This file adapts the internal SST core to the platform-facing `sst_ops` and `compress_sst_ops` interfaces. It handles PCM/compress stream open/close/control, runtime power, timestamps, caps reporting, metadata, byte-stream commands, and registration of the DSP endpoint.

## Important APIs/Data Structures
- `pcm_ops` implements PCM open/init/start/drop/pause/resume/timestamp/send-byte-stream/close/power callbacks.
- `compr_ops` implements compressed open/close/start/drop/drain/pause/resume/timestamp/ack/caps/metadata/power callbacks.
- `sst_dsp_device` is the static `sst_device` registered with the Atom platform layer.
- Utility APIs include `free_stream_context()`, `sst_get_sfreq()`, `sst_get_num_channel()`, and `sst_get_stream()`.
- Compress caps are described by `caps_mp3`, `caps_aac`, and `sst_cdev_caps()`.

## Control Flow
Platform PCM open calls `sst_open_pcm_stream()`, which allocates a firmware stream through `sst_get_stream()`. Compress open resumes runtime PM, allocates a stream, and stores callbacks for period and drain events. Runtime power on resumes the device and loads firmware if the DSP is reset and this is the first user. Stream control wrappers validate state and delegate to `sst_stream.c`. Timestamp reads copy firmware timestamp slots from mailbox memory and convert byte counters into ALSA pointer/delay or compress timestamp fields. Registration sets `sst_dsp_device.dev` and calls `sst_register_dsp()`.

## Dependencies
This file depends on ALSA PCM/compress APIs, runtime PM, math helpers, `sst-mfld-platform.h`, `sst.h`, and firmware IPC/stream definitions. Stream operations are implemented in `sst_stream.c`; message posting and waits are implemented in `sst_pvt.c` and `sst_ipc.c`.

## Integration Points
`sst_register()` is called from `sst_context_init()` after firmware request setup. The Atom platform driver consumes `pcm_ops` and `compr_ops` through the global registered `sst_device`. The controls file sends arbitrary byte streams through `pcm_ops.send_byte_stream`.

## Risks
Runtime PM reference balance is split between platform open/close, compress open/free, and direct byte-stream sends. `sst_power_control()` uses PM usage count to decide whether to load firmware, which is sensitive to nested users. Compress close does not call runtime put directly after free-stream in this file; platform free powers down separately. Timestamp math assumes firmware counters are sane and monotonic.

## Test/Build Signals
Runtime signals include successful DSP registration, firmware load on first power, valid PCM/compress stream allocation, accurate pointer/delay reporting, MP3/AAC caps reporting, and clean runtime PM autosuspend. Build signal is successful link of the core object with platform-facing symbols.
