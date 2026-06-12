# Research: sources/linux/arch/arm/mach-spear/headsmp.S

## Purpose
This assembly file is the SPEAr13xx secondary CPU holding-pen entry point. It keeps secondaries spinning until the primary releases them, re-enables coherency, and then hands control to the generic ARM secondary startup code.

## Important APIs/Data Structures
The exported symbol is `spear13xx_secondary_startup`. The code reads the hardware CPU ID from `MPIDR`, compares it against the shared `spear_pen_release` variable, and later branches to `secondary_startup`.

## Control Flow
A secondary enters the holding pen, computes its CPU ID, repeatedly loads `spear_pen_release`, and spins until the variable equals its ID. Once released, it re-enables coherency bits in CP15 auxiliary control state and branches into generic secondary startup.

## Dependencies
It depends on the global `spear_pen_release` variable from `platsmp.c` and on that file publishing a visible release value with proper cache synchronization. It also depends on ARM `secondary_startup`.

## Integration Points
`platsmp.c` writes the entry address of this routine into a system SRAM location and later uses `spear_pen_release` to release specific CPUs. The header `generic.h` exposes the symbol to C-side setup code.

## Risks
Holding-pen schemes are cache-coherency sensitive by definition; if the release variable is not visible to non-coherent observers, secondaries spin forever. The comments in the C side acknowledge this is delicate "cargo culted" code.

## Test/Build Signals
Build signals are successful assembly and linkage with the shared variable. Runtime confirmation is that secondaries leave the pen only when the primary releases them and then boot successfully.
