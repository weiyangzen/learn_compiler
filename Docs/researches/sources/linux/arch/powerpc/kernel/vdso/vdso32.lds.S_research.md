# Research: sources/linux/arch/powerpc/kernel/vdso/vdso32.lds.S

## Purpose
This linker script defines the ELF layout, exported ABI, program headers, and retained/discarded sections for the 32-bit PowerPC vDSO shared object.

## Important APIs/Data Structures
- Places hash/dynamic/symbol/version sections, `.text`, fixup sections, `.eh_frame`, relocations, and final `_end`.
- Defines `PHDRS` with a single executable `PT_LOAD`, plus `PT_DYNAMIC`, `PT_NOTE`, and `PT_GNU_EH_FRAME`.
- `VERSION` block exports the user-visible vDSO symbols.
- Defines aliases such as `VDSO_sigtramp32` and `VDSO_sigtramp_rt32`.

## Control Flow
This is a build-time layout specification rather than runtime logic. It orders input sections, records fixup range symbols for later boot-time patching, constrains exported symbols, and discards data/bss sections that do not belong in the final read-only executable image.

## Dependencies
- Includes shared vDSO and linker macro headers.
- Must match the section names emitted by the vDSO assembly/C objects and the fixup code in `vdso.c`.

## Integration Points
- Drives final linking of `vdso32.so.dbg`.
- Supplies exported symbol names and fixup-section boundary symbols consumed later by the kernel.

## Risks
- The vDSO ABI is defined here as much as in code; symbol export changes or section placement changes can break user space.
- The single-PT_LOAD strategy and discard list are deliberate hardening/size decisions.

## Test/Build Signals
- Build-time correctness is reflected in a linkable, checked `vdso32.so.dbg`.
- Runtime correctness depends on exported symbols and fixup ranges matching the kernel’s expectations.
