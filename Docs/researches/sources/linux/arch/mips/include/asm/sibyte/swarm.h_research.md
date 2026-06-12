# Research: sources/linux/arch/mips/include/asm/sibyte/swarm.h

## Purpose
This header captures board-level constants for the Sibyte SWARM, LittleSur, and CRhone platforms. It translates board selection into feature flags and physical resource assignments for LEDs, IDE, and PCMCIA.

## Important APIs/Data Structures
The file is macro-only. It defines `SIBYTE_BOARD_NAME` strings for each board variant, feature flags such as `SIBYTE_HAVE_PCMCIA`, `SIBYTE_HAVE_IDE`, and `SIBYTE_DEFAULT_CONSOLE` for LittleSur, plus board bus mappings including `LEDS_CS`, `LEDS_PHYS`, optional `IDE_CS`/`IDE_PHYS`/`K_GPIO_GB_IDE`/`K_INT_GB_IDE`, and optional `PCMCIA_CS`/`PCMCIA_PHYS`/`K_GPIO_PC_READY`/`K_INT_PC_READY`.

## Control Flow
Control is entirely through preprocessor selection. The chosen board config determines which board string and feature flags are compiled in, and subsequent `#ifdef SIBYTE_HAVE_IDE` / `#ifdef SIBYTE_HAVE_PCMCIA` sections conditionally expose the associated bus and interrupt wiring macros.

## Dependencies
The header depends on `<asm/sibyte/sb1250.h>` and `<asm/sibyte/sb1250_int.h>` for SoC-level register and interrupt constants, and on the corresponding board Kconfig symbols (`CONFIG_SIBYTE_SWARM`, `CONFIG_SIBYTE_LITTLESUR`, `CONFIG_SIBYTE_CRHONE`) for selection.

## Integration Points
Platform init code can use this header to select the boot console, initialize front-panel LEDs, wire up generic-bus IDE, or expose PCMCIA ready interrupts using board-specific GPIO/interrupt numbers. It acts as the small handoff layer between generic Sibyte support and board wiring.

## Risks
Because the file mixes board identity with capability flags, a bad config selection changes both descriptive strings and actual peripheral wiring. The feature macros are simple `#define`s rather than booleans in a typed structure, so downstream code relies on consistent preprocessor usage. Physical addresses and interrupt derivations are hardware ABI and easy to break by accidental edits.

## Test/Build Signals
Build signal: successful compilation of board-specific code paths under each SWARM-family configuration. Runtime signals are correct board-name logging, working LED output, correct IDE presence/absence behavior, and PCMCIA ready interrupts only on boards that actually wire them.
