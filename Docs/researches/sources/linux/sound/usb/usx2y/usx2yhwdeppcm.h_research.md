# Research: sources/linux/sound/usb/usx2y/usx2yhwdeppcm.h

## Purpose
This header defines the shared-memory layout and creation API for the legacy US-X2Y hwdep PCM mmap transport.

## Important APIs/Data Structures
Constants `MAXPACK`, `MAXBUFFERMS`, `MAXSTRIDE`, and `SSS` determine buffer sizing. `struct snd_usx2y_hwdep_pcm_shm` contains playback and two capture buffers, ISO head/start indices, an array of captured ISO frame/offset/length descriptors, and a captured frame counter. It declares `usx2y_hwdep_pcm_new()`.

## Control Flow
The header has no executable flow. Runtime code fills capture buffers and descriptor rings from capture URB completions, userspace reads/writes the mmaped buffers, and playback URBs use the recorded capture ISO layout to shape outgoing packets.

## Dependencies
It relies on `PAGE_ALIGN` and kernel integer types being visible where included. It is included by `usbusx2y.h`, so the structure is available to all legacy driver files.

## Integration Points
`usx2yhwdeppcm.c` allocates and mmaps this structure. `struct usx2ydev` stores a pointer to it. Userspace JACK integration depends on this exact memory contract.

## Risks
The layout is mmap ABI and includes volatile fields for synchronization, so changes require userspace coordination. Buffer sizing is fixed around legacy assumptions for packet size, buffering time, and sample stride.

## Test/Build Signals
Compile-time signals include size/alignment availability and successful `usx2yhwdeppcm.c` integration. Runtime signals include mmap size checks, correct ISO descriptor updates, userspace-visible head counters, and stable playback/capture under low-latency JACK settings.
