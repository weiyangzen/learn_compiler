# Research: sources/linux/arch/powerpc/platforms/82xx/Makefile

## Purpose
This Makefile assembles the 82xx/PQ2 platform objects selected by Kconfig.

## Important APIs/Data Structures
The main interface is the object list: `pq2.o` when `CONFIG_CPM2` is enabled, plus board-specific `ep8248e.o` and `km82xx.o`.

## Control Flow
There is no runtime flow. The file conditionally includes the common PQ2 restart code and each board port based on configuration.

## Dependencies
Depends on the Kconfig symbols in the same platform directory.

## Integration Points
Links the common `pq2.c` support into both board builds and ensures board files are only present when the corresponding platform symbol is enabled.

## Risks
Because common restart support is tied to `CONFIG_CPM2`, configurations without CPM2 omit `pq2.o`, which would also remove its exported restart path.

## Test/Build Signals
The linked object set in the final 82xx platform archive is the build signal. No direct runtime behavior originates here.
