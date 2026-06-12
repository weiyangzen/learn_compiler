# Research: sources/linux/arch/sparc/prom/Makefile

## Purpose
Defines the composition of the SPARC PROM support library, selecting 32-bit versus 64-bit and arch-specific objects by `BITS` and config.

## Important APIs/Data Structures
- Kbuild members include `bootstr_$(BITS).o`, `init_$(BITS).o`, `misc_$(BITS).o`, `console_$(BITS).o`, `printf.o`, and `tree_$(BITS).o` plus `memory.o`, `mp.o`, `ranges.o`, `p1275.o`, and `cif.o` where applicable.

## Control Flow
- The file uses `lib-y` and conditional `lib-$(CONFIG_SPARC32)` or `lib-$(CONFIG_SPARC64)` assignments to pick the correct PROM support set.

## Dependencies
- Depends on the `BITS` variable and the SPARC32 or SPARC64 configuration split.

## Integration Points
- Builds the PROM abstraction layer that early boot, console, device-tree, and reboot paths use before the full platform stack is available.

## Risks
- The library is version- and ABI-sensitive; wrong object selection would strand early boot or console code without the correct PROM calling convention.

## Test/Build Signals
- Build signal is successful linkage of the PROM archive for the chosen SPARC target.
