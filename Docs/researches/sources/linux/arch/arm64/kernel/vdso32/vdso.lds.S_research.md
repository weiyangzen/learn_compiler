# Research: sources/linux/arch/arm64/kernel/vdso32/vdso.lds.S

## Purpose
- Defines the ELF layout and exported ABI for the compat 32-bit vDSO.

## Important APIs/Data Structures
- Exports `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_clock_getres`, `__vdso_clock_gettime64`, and `__vdso_clock_getres_time64`.
- Creates explicit `PT_LOAD`, `PT_DYNAMIC`, and `PT_NOTE` headers.
- Includes `VDSO_VVAR_SYMS` so common vvar data can be mapped consistently.

## Control Flow
- Places ELF metadata, notes, dynamic sections, rodata, text, relocations, and ARM unwind/index sections in a controlled order.
- Discards writable data and BSS to keep the image effectively read/execute.

## Dependencies
- Depends on compat ARM ELF format, shared datapage macros, and generic linker helpers.

## Integration Points
- Used by the compat vDSO Makefile to link the final shared object.
- `vdso.c` later maps the resulting blob into AArch32 tasks.

## Risks
- Exported symbol names are the compat userspace ABI and must stay stable.
- The presence of ARM-specific sections like `.ARM.exidx` and `.ARM.attributes` means compat toolchain behavior matters.

## Test/Build Signals
- The `VERSION` block makes the exported ABI explicit and easy to inspect with ELF tools.
- Fill value `=0xe7f001f2` on `.text` is a recognizable ARM padding/debug signal.
