# Research: sources/linux/arch/m68k/amiga/config.c

## Purpose
Main Amiga machine setup file: parses bootinfo, identifies hardware, registers memory/resources, installs machine hooks, provides timer/reset/debug helpers, and exposes hardware descriptions.

## Important APIs/Data Structures
Key globals are `amiga_eclock`, `amiga_colorclock`, `amiga_chipset`, `amiga_vblank`, `amiga_hw_present`, and model tables. Core functions include `amiga_parse_bootinfo()`, `config_amiga()`, `amiga_sched_init()`, `amiga_reset()`, `amiga_get_model()`, `amiga_get_hardware_list()`, and early `debug=` handlers.

## Control Flow
Bootinfo parsing captures model, clocks, chipset, chip RAM size, vblank, and Zorro autoconfig entries. `amiga_identify()` synthesizes present hardware flags from model and custom-chip IDs. `config_amiga()` installs `mach_*` hooks, claims motherboard and RAM resources, initializes chip RAM and sound, and applies model-specific quirks. The scheduler path programs CIA B timer A and registers a clocksource. Separate early-param handlers enable memory or serial debug consoles.

## Dependencies
Depends on bootinfo records, custom hardware register access, Zorro support, `amiints.c`, `cia.c`, `chipram.c`, `amisound.c`, and generic clocksource/console infrastructure.

## Integration Points
This is the central integration point for the Amiga port. All Amiga machine hooks, IRQ init, beep support, platform resources, and debug facilities flow through here.

## Risks
Hardware probing mixes bootinfo trust with live register inspection and model heuristics. Memory pruning for Zorro II RAM on Zorro III systems can be surprising. Reset code is architecture-specific and disables translation manually, so regressions are catastrophic.

## Test/Build Signals
Built for every Amiga kernel. Validation includes correct model detection, working timer interrupts, sane `/proc/hardware` output, stable reboot, and optional early debug console output.
