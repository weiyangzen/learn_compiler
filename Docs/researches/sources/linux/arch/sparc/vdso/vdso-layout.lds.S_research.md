# Research: sources/linux/arch/sparc/vdso/vdso-layout.lds.S

## Purpose
Defines the common section layout and program headers for SPARC vDSO shared objects.

## Important APIs/Data Structures
- Major layout pieces include `VDSO_VVAR_SYMS`, `.dynamic`, `.rodata`, `.note`, `.eh_frame*`, and `.text`.
- Program headers are explicitly declared in `PHDRS` as `PT_LOAD`, `PT_DYNAMIC`, `PT_NOTE`, and `PT_GNU_EH_FRAME`.

## Control Flow
- The script places the shared VVAR data before the vDSO text, then lays out dynamic and read-only sections, emits the note and unwind data, and finally places executable text.
- It also discards sections that should never ship in the runtime image.

## Dependencies
- Included by both the 64-bit and compat 32-bit SPARC vDSO linker scripts.

## Integration Points
- Provides the common memory image contract that the build rules and `vdso2c` host tool both depend on.

## Risks
- Linker scripts are brittle: changing placement or program-header flags can silently introduce relocations, writable segments, or broken VVAR mapping assumptions.

## Test/Build Signals
- Build signals are successful linkage of the vDSO `.so.dbg` images and validation by the generic vDSO checker.
