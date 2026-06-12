# Research: sources/linux/arch/riscv/kernel/compat_vdso/note.S

## Purpose
Supplies the ELF note section content for the compat VDSO by reusing the generic VDSO note assembly.

## Important APIs/Data Structures
- Single include of `../vdso/note.S`.

## Control Flow
No runtime control flow; this is binary metadata assembly that becomes part of the compat VDSO ELF.

## Dependencies
Depends on the generic VDSO note implementation and the compat linker flow.

## Integration Points
Ensures the compat VDSO carries the expected note data alongside its executable entry points.

## Risks
- Metadata mismatches can affect tooling or loader expectations even though there is no direct runtime code path.

## Test/Build Signals
- Added to `obj-compat_vdso` in the compat VDSO Makefile.
