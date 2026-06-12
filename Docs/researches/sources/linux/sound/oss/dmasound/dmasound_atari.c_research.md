# Research: sources/linux/sound/oss/dmasound/dmasound_atari.c

## Purpose
This file implements the Atari TT and Falcon backend for the legacy OSS dmasound framework. It supplies machine hooks for DMA allocation, Timer A IRQ setup, hardware initialization, format selection, sample translation/expansion, playback queue programming, mixer ioctls, and module init/exit.

## Important APIs and Data Structures
The backend exports itself through `module_init(dmasound_atari_init)` and `module_exit(dmasound_atari_cleanup)`. It defines two `MACHINE` instances, `machTT` and `machFalcon`, plus default `SETTINGS` for TT, Falcon, and software `/dev/dsp` behavior. Translation tables are represented by `TRANS` instances: `transTTNormal`, `transTTExpanding`, `transFalconNormal`, and `transFalconExpanding`.

Important functions include the many `ata_ct_*` normal copy/translate routines, `ata_ctx_*` expanding/resampling routines, `AtaAlloc()`, `AtaFree()`, `AtaIrqInit()`, optional `AtaIrqCleanUp()`, `TTInit()`, `FalconInit()`, `TTSetFormat()`, `FalconSetFormat()`, `TTSetVolume()`, `FalconSetVolume()`, tone/gain setters, `AtaPlayNextFrame()`, `AtaPlay()`, `AtaInterrupt()`, mixer ioctl handlers, queue setup/open hooks, and state info formatters.

## Control Flow
Initialization checks for Atari PCM hardware. If a Falcon codec is present, it assigns `machFalcon`; if Microwire is present, it assigns `machTT`; otherwise it returns `-ENODEV`. It refuses to start if MFP Timer A is already in use, then calls the shared `dmasound_init()`. Cleanup calls `dmasound_deinit()`.

Format setup chooses a hardware rate near the requested software rate when within `catchRadius`; otherwise it selects an expanding translation path that duplicates samples according to `expand_bal`. TT supports only 8-bit modes and fixed TT rates. Falcon supports 8-bit and 16-bit modes, but forces 16-bit playback to stereo and programs Falcon matrix/DMA registers.

Playback uses the shared `write_sq` queue. `AtaPlay()` disables Timer A IRQ, checks whether one or two frames can be programmed, and calls `AtaPlayNextFrame()` to set DMA base/end addresses and enable repeat playback. `AtaInterrupt()` accounts for completed active frames, turns off DMA when empty, wakes writers and sync waiters, and refills DMA when safe. Mixer ioctls convert OSS volume/tone/gain values to LM1992 Microwire commands on TT or Falcon attenuation/input-gain registers.

## Dependencies
The backend depends on Atari architecture hardware definitions for MFP Timer A, DMA sound registers, Microwire commands, STRAM allocation, `virt_to_phys()`, Atari IRQ enable/disable helpers, OSS soundcard ioctl constants, and shared dmasound globals/types from `dmasound.h`.

## Integration Points
The file integrates with `dmasound_core.o` through the `MACHINE` vtable and global `dmasound` settings. It integrates with hardware through `tt_dmasnd`, `st_mfp`, `sound_ym`, `atari_microwire_cmd()`, `DMASNDSetBase()`, and `DMASNDSetEnd()`. User-facing integration is legacy OSS `/dev/dsp`, `/dev/audio`, and `/dev/mixer` behavior.

## Risks
The playback path is tightly coupled to Timer A interrupt timing and shared queue state; missed interrupts can replay a frame and recover only after a later IRQ. The translation routines rely on correct frame sizes, stereo/mono assumptions, and user-copy safety; there is a visible loop bug risk in `ata_ct_u16le()` mono handling because the loop body does not decrement `count`. Falcon 16-bit mono requests are forced to stereo. Direct hardware register programming and Microwire commands have little runtime validation. State-info formatting uses `sprintf()` into a bounded buffer and trims only after overflow is detected.

## Test and Build Signals
Build success requires Atari architecture headers and dmasound core symbols. Runtime success is indicated by backend detection on TT or Falcon hardware, successful Timer A IRQ registration, OSS device initialization, audible playback at supported rates/formats, working mixer volume/speaker/tone controls, and write queue drain wakeups. Failure signals include `-ENODEV` on missing PCM/CODEC/MICROWIRE hardware, `-EBUSY` if Timer A is already in use, no playback interrupts, repeated frames, queue stalls, or `-EFAULT` from user sample conversion.
