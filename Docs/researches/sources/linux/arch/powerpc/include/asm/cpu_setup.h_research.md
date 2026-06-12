# Research: sources/linux/arch/powerpc/include/asm/cpu_setup.h

## Purpose
Declares the per-CPU-family early setup and restore entry points used by the PowerPC CPU identification table.

## Important APIs/data structures
The file exports `__setup_cpu_*` and `__restore_cpu_*` functions for POWER7-POWER10, e500/e6500 families, multiple 4xx variants, classic 6xx/7xx/G4, PPC970, and PA6T.

## Control flow
There is no local logic. `cputable` entries reference these functions through `cpu_setup_t` and `cpu_restore_t`, and boot or resume code invokes the selected implementation after CPU identification.

## Dependencies
The prototypes are coupled to `struct cpu_spec` from `cputable.h`, though the header only forward-references that type through the function signatures.

## Integration points
Consumed by `asm/cputable.h` initializers and by low-level boot/resume code implementing CPU-specific cache, HID, barrier, and erratum setup.

## Risks
The file is just a declaration list, but it is a key linkage contract: missing or mismatched implementations would break boot for the corresponding CPU model.

## Test/build signals
Build signals are linkage of all selected CPU setup functions for a given config. Runtime confidence comes from boot and suspend/resume on each supported CPU family.
