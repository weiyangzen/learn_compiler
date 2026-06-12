# Research: sources/linux/arch/arm/vdso/vdso.lds.S

## Purpose
This linker script defines the final ELF shape of the ARM vDSO: section order, exported symbols, program headers, permissions, and versioned public symbol set.

## Important APIs/data structures
- `VDSO_VVAR_SYMS`: macro expansion for vvar symbol placement.
- Explicit sections for `.hash`, `.dynsym`, `.dynstr`, `.note.*`, `.eh_frame*`, `.dynamic`, `.rodata`, `.text`, `.got`, `.rel.plt`.
- Fill pattern `=0xe7f001f2` for `.text`, an undefined ARM instruction used as padding/trap pattern.
- `PHDRS` block with `text`, `dynamic`, `note`, and `eh_frame_hdr`.
- `VERSION` block exporting:
  - `__vdso_clock_gettime`
  - `__vdso_gettimeofday`
  - `__vdso_clock_getres`
  - `__vdso_clock_gettime64`
  - `__vdso_clock_getres_time64`

## Control flow
Link-time only. The script places dynamic loader metadata first, emits notes and unwind info, then read-only code/data, discards writable sections, and forces a single read/execute PT_LOAD segment plus separate note/dynamic metadata program headers.

## Dependencies
- `asm/vdso.h` and `vdso/datapage.h` for VVAR symbol macros.
- Input sections emitted by `note.c` and `vgettimeofday.c`.
- Toolchain support for the ARM ELF output formats declared in `OUTPUT_FORMAT`.

## Integration points
- Consumed by the vDSO link step in `arch/arm/vdso/Makefile`.
- Defines the ABI-visible symbol versioning that glibc and other user-space loaders expect.

## Risks
- vDSO ABI stability depends heavily on this script; exported symbol changes or section-permission mistakes can break user space.
- Discarding writable sections is intentional, but any future code needing data storage must route through vvar instead.

## Test/build signals
- Successful shared-object link with one PT_LOAD segment and expected exported symbol versions.
- `cmd_vdso_check` from the generic vDSO build should catch layout regressions.
