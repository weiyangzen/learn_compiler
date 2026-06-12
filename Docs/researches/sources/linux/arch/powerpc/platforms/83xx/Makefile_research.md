# Research: sources/linux/arch/powerpc/platforms/83xx/Makefile

## Purpose
This Makefile defines how the 83xx platform archive is built, including common support, suspend support, board files, MCU support, and SoC-family USB helpers.

## Important APIs/Data Structures
The key build mapping is: `misc.o` always built, `suspend.o` and `suspend-asm.o` under `CONFIG_SUSPEND`, board files by board config symbol, and USB helper objects keyed to helper CPU-family symbols.

## Control Flow
There is no runtime flow. The file selects the compilation and linkage of each support file based on config state.

## Dependencies
Depends on the matching Kconfig symbols in the same platform directory.

## Integration Points
Links common support (`misc.o`) into every 83xx build and conditionally adds the specialized board, power-management, MCU, and USB setup code analyzed in this subset.

## Risks
Since suspend support is split between C and assembly objects, missing one side would be fatal, but the Makefile couples them correctly. USB helper code is shared across multiple boards and selected by family symbols rather than board symbols.

## Test/Build Signals
The final linked object set is the build signal. There are no direct runtime effects from the Makefile.
