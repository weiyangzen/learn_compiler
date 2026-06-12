# Research: sources/linux/arch/m68k/amiga/Makefile

## Purpose
Selects the Amiga-specific object files to compile into the m68k architecture build.

## Important APIs/Data Structures
Uses `obj-y` for `config.o amiints.o cia.o chipram.o amisound.o platform.o` and `obj-$(CONFIG_AMIGA_PCMCIA)` for `pcmcia.o`.

## Control Flow
No runtime logic exists. Build-time expansion always includes core Amiga platform support and conditionally adds PCMCIA support.

## Dependencies
Depends on `CONFIG_AMIGA` being selected by higher-level Kbuild and `CONFIG_AMIGA_PCMCIA` from `Kconfig.bus`.

## Integration Points
This Makefile is the build entry point for all listed Amiga source files and reflects the split between mandatory platform support and optional PCMCIA support.

## Risks
If an object is omitted here, the corresponding platform functionality disappears even if Kconfig exposes it. Conditional PCMCIA inclusion must stay aligned with the symbols used in bus configuration and platform code.

## Test/Build Signals
Signals are whether the expected Amiga objects compile and whether `pcmcia.o` appears only under `CONFIG_AMIGA_PCMCIA`.
