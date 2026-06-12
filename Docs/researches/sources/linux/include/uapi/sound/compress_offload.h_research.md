# Research: sources/linux/include/uapi/sound/compress_offload.h

## Purpose
This header defines the ALSA compressed offload UAPI for DSP-backed compressed audio playback, capture, and accelerator-style non-realtime tasks. It covers stream parameters, capabilities, timestamps, availability, metadata, state, task submission, and IOCTL command numbers.

## Important APIs and Data Structures
Versioning is exported via `SNDRV_COMPRESS_VERSION`. Stream setup structures include `snd_compressed_buffer`, `snd_compr_params`, `snd_compr_caps`, and `snd_compr_codec_caps`. Runtime reporting uses `snd_compr_tstamp`, `snd_compr_tstamp64`, `snd_compr_avail`, and `snd_compr_avail64`. Direction and task state enums include `snd_compr_direction` and `snd_compr_state`.

Metadata and task APIs use `snd_compr_metadata`, `snd_compr_task`, `SND_COMPRESS_TFLG_NEW_STREAM`, and `snd_compr_task_status`. IOCTLs include version, caps, codec caps, set/get params, set/get metadata, timestamp/avail, pause/resume/start/stop/drain/next-track/partial-drain, and task create/free/start/stop/status.

## Control Flow
A stream client queries capabilities, selects codec and buffer parameters, sets params, writes or reads compressed data through the device, starts the stream, monitors timestamps and available space, then drains or stops. Task mode uses dma-buf file descriptors and sequence numbers to submit bounded input/output operations and poll task status until finished.

## Dependencies
It includes `linux/types.h`, `sound/asound.h` for protocol-version helpers, and `sound/compress_params.h` for codec IDs, descriptors, and `struct snd_codec`. Structures are packed and 4-byte aligned to stabilize the userspace ABI.

## Integration Points
The header is consumed by ALSA compressed offload drivers, libasound compress plugins, Android/Linux media stacks, and DSP firmware frontends. It connects codec capability negotiation from `compress_params.h` with runtime control operations similar to ALSA PCM triggers.

## Risks
Timestamp counters have 32-bit and 64-bit variants; long-running streams should prefer the 64-bit forms to avoid wrap. Runtime parameter mutation is limited, so clients must not assume buffer params can change after setup. Task APIs pass file descriptors and sizes; drivers must validate dma-buf access and fragment bounds. Packed structures require exact ABI preservation.

## Test and Build Signals
Tests should compile with `compress_params.h`, query caps/codec caps, set a simple codec parameter set, start/stop/drain a stream, compare 32-bit and 64-bit timestamp behavior, and exercise task lifecycle including invalid sequence numbers and oversized input.
