# Research: sources/linux/arch/m68k/atari/debug.c

## Purpose
Provides Atari early debug console output paths over MFP serial, SCC serial, MIDI, or parallel printer ports.

## Important APIs/Data Structures
Defines `atari_console_driver`, output helpers `ata_mfp_out()`, `ata_scc_out()`, `ata_midi_out()`, `ata_par_out()`, setup helpers `atari_init_mfp_port()`, `atari_init_scc_port()`, `atari_init_midi_port()`, global `atari_SCC_reset_done`, and early param parser `atari_debug_setup()`.

## Control Flow
Each backend writes characters with hardware-specific polling and newline translation. Port-init helpers program baud, framing, clock sources, and reset state for the chosen device. Early boot parameter `debug=` selects a backend, optionally aliases `ser` to a machine-dependent default, initializes the port, assigns the console write callback, and registers the console once.

## Dependencies
Depends on Atari MFP/SCC/ACIA/PSG register definitions, `early_param`, and console core infrastructure.

## Integration Points
This file gives the Atari port an early diagnostic path before full drivers load. It complements, but is separate from, the main platform configuration in `config.c`.

## Risks
It directly reprograms serial or parallel hardware that later drivers may also expect to initialize. Timing loops avoid `udelay()` early in boot, so behavior depends on hardware assumptions. Choosing the wrong backend can leave the console silent without obvious fallback.

## Test/Build Signals
Built for Atari always. Validation is early `debug=` console output on the selected transport and lack of interference with later serial/parallel usage.
