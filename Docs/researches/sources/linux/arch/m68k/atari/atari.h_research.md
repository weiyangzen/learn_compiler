# Research: sources/linux/arch/m68k/atari/atari.h

## Purpose
Declares local Atari platform entry points used across the Atari directory.

## Important APIs/Data Structures
Forward-declares `struct rtc_time` and declares `atari_init_IRQ()`, `atari_microwire_cmd()`, `atari_mksound()`, `atari_sched_init()`, `atari_mste_hwclk()`, and `atari_tt_hwclk()`.

## Control Flow
No runtime flow exists in the header.

## Dependencies
Only basic C compilation and consumers that need these function prototypes.

## Integration Points
Used by Atari platform setup and interrupt code to bind together timer, sound, and IRQ subsystems.

## Risks
Low risk; the primary concern is prototype drift across implementation files.

## Test/Build Signals
Compile-time consistency across Atari objects is the main signal.
