# Research: sources/linux/sound/oss/dmasound/dmasound_q40.c

## Purpose

`dmasound_q40.c` is the Q40/Q60 backend for the legacy OSS dmasound core. It implements 8-bit DAC playback using the Q40 sample interrupt hardware, sample-rate adaptation between requested OSS rates and the hardware's 10 kHz or 20 kHz modes, and the `MACHINE` hooks consumed by `dmasound_core.c`.

## Important APIs and Data Structures

- Backend machine descriptor: `machQ40`, installed by `dmasound_q40_init()` only when `MACH_IS_Q40` is true.
- Default settings: `def_hard` is unsigned 8-bit mono 10 kHz, while `def_soft` is unsigned 8-bit mono 8 kHz.
- Translation tables: `transQ40Normal`, `transQ40Expanding`, and `transQ40Compressing` select direct copy, repeated-sample expansion, or input-skipping compression.
- Rate-conversion state is held in `expand_bal` and `expand_data`.
- Playback globals `q40_pp` and `q40_sc` track the current output pointer and remaining sample count for the interrupt handlers.

## Control Flow

Module init checks `MACH_IS_Q40`, assigns `machQ40`, installs default settings, and calls `dmasound_init()`. IRQ initialization requests `Q40_IRQ_SAMPLE` with the stereo handler initially; each frame load later re-registers the IRQ with the mono or stereo handler based on `dmasound.soft.stereo`.

`Q40Init()` chooses whether the requested soft rate is within `catchRadius` of 10 kHz or 20 kHz. If close, it snaps the soft rate to the hardware rate and uses normal translation. If not close, it uses expanding translation, except rates above about 20.2 kHz are compressed down to 20 kHz. All hardware output is forced to 8-bit.

`Q40Play()` starts only when no frame is active and a full fragment is available unless syncing allows a partial fragment. `Q40PlayNextFrame()` selects the current queue buffer, programs sample rate and interrupt enable registers, and records the pointer/count used by interrupt handlers. `Q40StereoInterrupt()` outputs pairs to `DAC_LEFT` and `DAC_RIGHT`; `Q40MonoInterrupt()` mirrors one sample to both DACs. When the frame is exhausted, `Q40Interrupt()` clears active state, decrements queue count, tries to start another frame, disables sample generation and centers the DACs if idle, and wakes core wait queues.

## Dependencies

This file depends on Q40 architecture headers for interrupt constants, master I/O registers, and DAC pointers. It also depends on dmasound core globals and types, OSS format constants, law conversion tables, user access helpers, and kernel IRQ/slab/module support.

## Integration Points

The dmasound core calls `Q40Alloc()`/`Q40Free()` for queue buffers, `Q40Init()` for rate and format setup, `Q40SetFormat()` for OSS format negotiation, `Q40Play()` for queue kicking, and `Q40Silence()` during reset, close, or module teardown. The backend reports only `AFMT_U8` as hardware-supported format and `DSP_CAP_BATCH` as its OSS capability.

## Risks

The driver repeatedly frees and requests the sample IRQ when switching mono/stereo playback, which is unusual and can fail at runtime. It accepts several 8-bit soft formats but reports only unsigned 8-bit as native hardware. The software rate conversion is simple nearest/repeat/drop logic, so audio quality and accounting depend on `expand_bal` staying synchronized. `Q40SetVolume()` is a stub, so mixer volume requests from the core cannot affect hardware output. The code uses global playback pointers rather than per-device state, which matches one Q40 device but limits generalization.

## Test/Build Signals

Build signals include Q40/m68k architecture symbols and the shared dmasound core. Runtime signals include successful `MACH_IS_Q40` gating, `Q40_IRQ_SAMPLE` registration, correct 10 kHz or 20 kHz hardware rate programming, mono and stereo interrupt output paths draining buffers, queue wakeups after each frame, centered DAC output after silence, and clean `dmasound_deinit()` interrupt cleanup in modular builds.
