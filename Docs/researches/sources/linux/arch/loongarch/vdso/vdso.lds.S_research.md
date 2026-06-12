# Research: sources/linux/arch/loongarch/vdso/vdso.lds.S

## Purpose
This linker script defines the layout, program headers, exported symbol versions, and discarded sections for the LoongArch vDSO shared object.

## Important APIs/data structures
- Section layout for `.hash`, `.dynsym`, `.note`, `.text`, `.eh_frame*`, `.dynamic`, `.rodata`.
- `PHDRS` entries `text`, `dynamic`, `note`, `eh_frame_hdr`.
- `VERSION` block exporting `__vdso_getcpu`, optional time functions, `__vdso_getrandom`, and `__vdso_rt_sigreturn`.
- Alias `VDSO_sigreturn = __vdso_rt_sigreturn`.
- `VDSO_VVAR_SYMS` macro inclusion.

## Control flow
- The script places vvar-related symbols first, starts loadable content at `SIZEOF_HEADERS`, lays out loadable sections, defines end markers, and discards writable data/BSS and metadata not wanted in the vDSO.
- It also assigns symbol visibility and versioning for the exported ABI set.

## Dependencies
- Generated asm offsets, vvar datapage definitions, and page-size constants.
- Build-time config guards such as `CONFIG_GENERIC_GETTIMEOFDAY`.

## Integration points
- Used by the vDSO Makefile when linking `vdso.so.dbg`.
- Defines the exact ABI surface and mapping shape that user-space sees.

## Risks
- Linker-script mistakes break the user ABI directly and may not be obvious until runtime.
- The discard rules intentionally remove writable sections; code added later must respect that constraint.

## Test/build signals
- Build signals: successful shared-object link and exported symbol set matching expectations.
- Runtime signals: correct vDSO symbol resolution and executable mapping behavior.
