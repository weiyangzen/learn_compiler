# Research: sources/linux/arch/m68k/amiga/amisound.c

## Purpose
Implements the simple Amiga beeper using chip RAM waveform data and audio DMA channel 2.

## Important APIs/Data Structures
Defines `amiga_init_sound()`, `amiga_mksound()`, timer callback `nosound()`, exported globals `amiga_audio_min_period` and `amiga_audio_period`, and static sine-wave sample data.

## Control Flow
Initialization allocates chip RAM for the waveform, copies the sample table, computes a divisor from `amiga_colorclock`, and optionally disables video if the framebuffer driver is absent. `amiga_mksound()` deletes any previous timeout, computes a period for the requested frequency, programs audio channel 2 registers, optionally arms a timer to stop playback, and enables DMA. `nosound()` disables DMA and restores the previous audio period.

## Dependencies
Depends on chip RAM allocation from `chipram.c`, Amiga custom-chip audio registers, timers/jiffies, and platform clock values initialized in `config.c`.

## Integration Points
`config_amiga()` uses this file for the machine beep hook and early sound setup. It also exports period controls for other Amiga audio code.

## Risks
Requires chip RAM and correct hardware timing assumptions. Because it manipulates shared audio hardware directly, interaction with framebuffer timing and other audio consumers can be fragile. Failing chip RAM allocation disables the feature quietly except for a critical log.

## Test/Build Signals
Built for all Amiga kernels. Runtime signals are successful boot-time chip RAM allocation and audible short beeps without destabilizing display or audio state.
