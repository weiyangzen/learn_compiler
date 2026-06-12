# Research: sources/linux/include/sound/pcm.h

## Purpose
This is ALSA's central PCM kernel API header. It defines hardware capability descriptions, driver operation callbacks, PCM device/substream/runtime state, hardware-constraint machinery, stream locking, state transitions, buffer helpers, transfer helpers, format/rate utilities, channel-map controls, mmap support, and 32/64-bit status ABI structures.

## Important APIs/Data Structures
Core structures are `struct snd_pcm_hardware`, `struct snd_pcm_ops`, `struct snd_pcm_file`, `struct snd_pcm_hw_rule`, `struct snd_pcm_hw_constraints`, rational/list/range constraint descriptors, timestamp config/report structures, `struct snd_pcm_runtime`, `struct snd_pcm_group`, `struct snd_pcm_substream`, `struct snd_pcm_str`, `struct snd_pcm`, `struct snd_pcm_chmap_elem`, `struct snd_pcm_chmap`, `struct snd_pcm_status64`, and `struct snd_pcm_status32`. Important APIs include `snd_pcm_new`, `snd_pcm_new_internal`, `snd_pcm_new_stream`, info/status/start/stop/open/release/mmap calls, stream lock helpers, constraint APIs, format/rate helpers, `snd_pcm_set_ops`, `snd_pcm_lib_ioctl`, period elapsed notification, userspace/kernel transfer helpers, buffer preallocation/managed allocation, mmap helpers, silence helpers, and channel-map control creation.

## Control Flow
A driver creates a PCM device and streams, installs `snd_pcm_ops`, advertises hardware constraints, and allocates buffers. Userspace opens a substream, negotiates hardware/software params, prepares, triggers start/stop/pause/resume/drain, transfers data by read/write or mmap, and receives period updates through `snd_pcm_period_elapsed`. Runtime state tracks hw/appl pointers, timestamps, thresholds, DMA buffer, wait queues, and constraints throughout the stream lifecycle.

## Dependencies
The header includes ALSA UAPI, memalloc, minors, poll, mm, bitops, PM QoS, refcount, and iov iterator support. OSS fields are included when `CONFIG_SND_PCM_OSS` is enabled; power-management and debug helpers are config-gated.

## Integration Points
Nearly every ALSA PCM driver includes this header. It integrates device minors, DMA allocation, OSS compatibility, procfs debug, channel mapping controls, HDA stream helpers, ASoC components, and userspace ioctl ABI.

## Risks
PCM state is highly concurrent: IRQs, mmap status/control pages, blocking reads/writes, trigger callbacks, linked substreams, and runtime PM all interact. Incorrect constraint setup can expose impossible formats or rates. Pointer arithmetic must respect `boundary` and frame alignment. Status ABI structs must remain stable across 32-bit and 64-bit userspace.

## Test/Build Signals
Build signals include broad ALSA driver coverage with OSS, PM, verbose procfs, and xrun-debug options. Runtime signals include successful hw_params negotiation, stable playback/capture, correct period interrupts, mmap/read/write transfers, suspend/resume, linked-stream triggering, channel-map controls, and accurate status/timestamp ioctls.
