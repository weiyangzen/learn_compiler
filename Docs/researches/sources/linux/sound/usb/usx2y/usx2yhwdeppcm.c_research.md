# Research: sources/linux/sound/usb/usx2y/usx2yhwdeppcm.c

## Purpose
This file implements the legacy US-X2Y "rawusb" hwdep PCM transport for JACK-oriented mmap use. It provides a separate hwdep device and PCM instance whose URBs DMA directly into shared memory that userspace can mmap.

## Important APIs/Data Structures
The exported API is `usx2y_hwdep_pcm_new()`. It uses `struct snd_usx2y_hwdep_pcm_shm` for playback/capture buffers and captured ISO metadata. It reuses standard audio helpers by directly including `usbusx2yaudio.c`, then overrides completion, prepare, open, hw_free, and mmap behavior for hwdep PCM.

## Control Flow
Opening the hwdep PCM device checks standard PCMs are idle and sets `USX2Y_STAT_CHIP_MMAP_PCM_URBS`; release clears it when idle. PCM prepare allocates shared memory, configures format/rate, starts capture first, waits until enough captured ISO frames exist, then starts playback. Completion handlers record capture ISO descriptors in shared memory, prepare playback packet descriptors from recorded capture lengths, submit next URBs, and update ALSA periods.

## Dependencies
It depends on ALSA hwdep/PCM APIs, Linux USB and page allocation APIs, `usbusx2yaudio.c` internals, and the shared-memory layout from `usx2yhwdeppcm.h`. It is enabled only when `nr_of_packs() == 1` support is compiled/selected.

## Integration Points
`usX2Yhwdep.c` calls `usx2y_hwdep_pcm_new()` after firmware load. Standard PCM open rejects use while mmap PCM mode is active, and hwdep open rejects use while standard streams are busy.

## Risks
Including a C file creates tight hidden coupling to static helpers. There appears to be a duplicated call to `usx2y_hwdep_urb_play_prepare()` in the hwdep completion path. Shared-memory indices are volatile/minimally synchronized with userspace. Only one-packet URB mode supports this path.

## Test/Build Signals
Build must cover both enabled and stub branches. Runtime tests need hwdep open/release mutual exclusion, mmap bounds, JACK-style playback/capture, one-packet mode, US-428 dual capture, disconnect during mmap, and period/xrun behavior.
