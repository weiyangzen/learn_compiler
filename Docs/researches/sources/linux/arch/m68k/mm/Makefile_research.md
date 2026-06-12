# Research: sources/linux/arch/m68k/mm/Makefile

## Purpose
This Kbuild file defines which m68k memory-management implementation objects are always built and which are selected by MMU family.

## Important APIs/Data Structures
The baseline object is `init.o`. Additional object groups are conditional on `CONFIG_MMU`, `CONFIG_MMU_MOTOROLA`, `CONFIG_MMU_SUN3`, and `CONFIG_MMU_COLDFIRE`. Notable objects selected here include `cache.o`, `fault.o`, `kmap.o`, `memory.o`, `motorola.o`, `sun3mmu.o`, `mcfmmu.o`, and shared `hwtest.o`.

## Control Flow
There is no runtime flow. At build time, Kbuild always includes `init.o`, adds `cache.o` and `fault.o` only when a generic MMU is present, and then selects one MMU-family-specific implementation cluster according to the chosen configuration.

## Dependencies
The file depends on Linux Kbuild variables and the corresponding source files in `arch/m68k/mm`. It assumes the selected MMU family objects provide a coherent implementation for the rest of the architecture memory-management code.

## Integration Points
This Makefile is the integration point between generic m68k kernel configuration and the actual MMU/cache/page-fault implementation chosen for Motorola, Sun3, or ColdFire hardware.

## Risks
The main risks are misconfigured object selection and cross-family assumptions. Because `fault.o` and `cache.o` are only included under `CONFIG_MMU`, non-MMU builds must avoid depending on their symbols elsewhere. Shared objects like `hwtest.o` appearing in multiple branches also need to stay interface-compatible.

## Test/Build Signals
Build signal: correct object selection and successful linkage for each MMU configuration. Any change here should be validated by building at least Motorola-MMU, Sun3-MMU, and ColdFire-MMU variants.
