# Research: sources/linux/arch/m68k/include/asm/flat.h

## Purpose
This header provides the m68k no-MMU customization for flat-format executable loading.

## Important APIs/Data Structures
Its only substantive API is `FLAT_PLAT_INIT(regs)`, layered on top of `asm-generic/flat.h`. The macro initializes register `d5` with `current->mm->start_data` when an `mm` exists.

## Control Flow
At process start, the flat loader invokes `FLAT_PLAT_INIT` as part of register setup. The macro conditionally checks `current->mm` and then seeds the register block.

## Dependencies
It depends on `asm-generic/flat.h`, the `current` task pointer, and a register structure with a `d5` field.

## Integration Points
This is part of the uClinux flat-binary exec path for m68k no-MMU systems.

## Risks
The interface is tiny but ABI-significant: userland startup code may rely on the register convention. Changes here can silently break flat-binary loaders or CRT assumptions.

## Test/Build Signals
Signals are successful loading and execution of flat binaries on m68k no-MMU builds.
