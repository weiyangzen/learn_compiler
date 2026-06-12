# Research: sources/linux/include/sound/seq_oss.h

## Purpose
This header defines the ALSA sequencer interface used by OSS-compatible sequencer emulation drivers and synthesizer backends.

## Important APIs and Data Structures
`struct snd_seq_oss_arg` describes an open OSS sequencer instance, including application index, file mode, sequencer mode, opened sequencer address, driver private data, and event-passing behavior. `struct snd_seq_oss_callback` contains owner, open/close, ioctl, patch loading, reset, and raw-event callbacks. `struct snd_seq_oss_reg` is the registration payload for OSS-visible synth devices. Constants define file access flags, synth/music modes, event passing modes, control rate, maximum queue length, and the device ID `SNDRV_SEQ_DEV_ID_OSS`.

## Control Flow
An OSS-compatible backend registers a `snd_seq_oss_reg` with callback operations. On OSS sequencer open, the emulation layer fills `snd_seq_oss_arg` with file and mode information, invokes the backend open callback, and stores the opened sequencer address and private data. Later ioctl, patch, reset, and raw event requests are routed through the callback table.

## Dependencies
The header depends on ALSA sequencer UAPI structures, the kernel sequencer interface, module ownership, and user pointer annotations for patch loading buffers.

## Integration Points
It connects legacy OSS sequencer behavior to ALSA sequencer clients and low-level synth drivers. The device ID is used by sequencer device registration so OSS emulation can bind to the correct backend.

## Risks
OSS semantics differ from native ALSA sequencer semantics, especially event-passing modes and file access flags. `load_patch()` receives a user pointer and must handle copy and bounds checks in its implementation. Backends must initialize `addr` and `private_data` during open or later callbacks may target invalid state.

## Test and Build Signals
Build signals include OSS sequencer emulation users compiling. Runtime signals include successful open/close under read, write, and nonblocking modes; correct ioctl and patch handling; expected event-passing behavior; and queue length/control-rate behavior matching OSS compatibility expectations.
