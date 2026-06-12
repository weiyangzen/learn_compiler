# Research: sources/linux/sound/oss/dmasound/dmasound_paula.c

## Purpose

`dmasound_paula.c` is the Amiga Paula backend for the legacy OSS dmasound core. It maps the generic `dmasound.mach` contract onto Amiga custom-chip audio DMA channels, chip RAM allocation, Paula interrupt handling, Amiga-specific sample translation, and simple volume/treble mixer controls.

## Important APIs and Data Structures

- Backend machine descriptor: `machAmiga`, installed by `amiga_audio_probe()`.
- Default settings: `def_hard` uses signed 8-bit mono 8 kHz, while `def_soft` accepts unsigned 8-bit mono 8 kHz by default.
- Translation table `transAmiga` provides handlers for mu-law, A-law, signed/unsigned 8-bit, and signed/unsigned 16-bit big/little endian input.
- Hardware helpers include `AmiAlloc()`, `AmiFree()`, `AmiIrqInit()`, `AmiIrqCleanUp()`, `AmiSilence()`, `AmiInit()`, `AmiSetFormat()`, `AmiSetVolume()`, `AmiSetTreble()`, `AmiPlay()`, `AmiPlayNextFrame()`, and `AmiInterrupt()`.
- `write_sq_block_size_half` and `write_sq_block_size_quarter` cache split points used to interleave/deinterleave Paula channel buffers.

## Control Flow

The platform probe installs `machAmiga`, copies default hard/soft settings, and calls the core `dmasound_init()`. Interrupt setup stops audio DMA first, then requests `IRQ_AMIGA_AUD0` with `AmiInterrupt()`.

`AmiInit()` stops DMA, converts the requested soft sample rate to a Paula period using `amiga_colorclock`, clamps it to hardware limits, updates all four audio channel periods, records the real hard speed, and assigns `transAmiga` as the write translator. `AmiSetFormat()` accepts 8-bit and pseudo-16-bit formats, sets soft sample size, updates DSP-visible state, and reinitializes hardware timing.

The translation callbacks copy from user memory into the core write queue's DMA buffers. For mono 8-bit, the data is direct or law/unsigned converted. For stereo 8-bit, left and right streams are split into separate halves of the buffer. For 16-bit, high bytes and low six-bit remnants are split across Paula channel pairs to implement pseudo 14-bit playback when volume is maximum.

`AmiPlay()` checks whether a frame is already loaded or playing, waits for full fragments unless syncing/posting, and preloads the next frame with `AmiPlayNextFrame()`. The interrupt handler shifts loaded/playing state, decrements queue count when a frame completes, wakes writers, starts another frame when available, stops DMA when idle, and wakes sync waiters on drain.

## Dependencies

This file depends on Amiga architecture headers for `amiga_custom`, CIA port access, chip RAM allocation, audio period globals, DMA masks, interrupt numbers, and `mach_heartbeat`. It also depends on the dmasound core's `write_sq`, `dmasound` global settings, law conversion tables, OSS mixer constants, and user access helpers.

## Integration Points

The backend is registered as a platform driver named `amiga-audio`. The dmasound core calls its `MACHINE` hooks for buffer allocation, interrupt lifecycle, format/rate initialization, playback kicking, mixer initialization/ioctl handling, write queue setup, and status text. `AmiStateInfo()` contributes volume lines to `/dev/sndstat`.

## Risks

Heartbeat handling shares the low-pass filter/power LED control line with audio treble state, so missed restore paths could affect machine heartbeat or filter behavior. Pseudo 14-bit playback only works at full left/right volume; other volumes force low channels off. Buffer splitting assumes the core block size is compatible with halves and quarters. The interrupt state machine depends on `write_sq.active` flag transitions matching the core queue state. Direct custom-chip register programming is hardware-sensitive and not portable outside Amiga builds.

## Test/Build Signals

Build signals include successful compilation only on Amiga-capable configurations with the required m68k architecture symbols. Runtime signals include successful `platform:amiga-audio` probe, `IRQ_AMIGA_AUD0` registration, chip RAM buffer allocation, correct sample rate clamping in `/dev/sndstat`, working volume and treble mixer ioctls, clean drain on `SNDCTL_DSP_SYNC`, and no state buffer overflow warning from `AmiStateInfo()`.
