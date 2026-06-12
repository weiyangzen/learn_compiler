# Research: sources/linux/arch/m68k/atari/atasound.c

## Purpose
Implements basic Atari sound/beeper control through the LM1992 microwire interface and YM2149 PSG.

## Important APIs/Data Structures
Exports `atari_microwire_cmd()` and `atari_mksound()`. Uses `tt_microwire` registers and `sound_ym` PSG registers, with constants `PSG_FREQ` and `PSG_ENV_FREQ_10`.

## Control Flow
Microwire commands write the control word and busy-wait until transmission completes. `atari_mksound()` disables generator A, computes a PSG period from the requested frequency, programs tone registers, optionally configures an envelope duration for timed playback, sets amplitude mode, and re-enables generator A.

## Dependencies
Depends on Atari sound hardware register definitions and local IRQ disabling for register consistency.

## Integration Points
`config_atari()` installs `atari_mksound` as the machine beep hook, and `ataints.c` uses `atari_microwire_cmd()` during IRQ init to enable PSG sound on some systems.

## Risks
Microwire transmission is synchronous and can block. Direct PSG programming assumes no higher-level sound subsystem is concurrently manipulating the same registers. Frequency and envelope calculations are approximate and hardware-specific.

## Test/Build Signals
Built for all Atari kernels. Runtime validation is successful audible beep output and correct LM1992 initialization on applicable machines.
