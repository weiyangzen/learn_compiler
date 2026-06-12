# Research: sources/linux/arch/arm64/kernel/vdso/vdso.lds.S

## Purpose
- Defines the final ELF layout, segments, exported symbols, and discarded sections for the 64-bit arm64 vDSO shared object.

## Important APIs/Data Structures
- `VDSO_VVAR_SYMS` reserves the vvar symbol area shared with kernel-managed data pages.
- The script creates explicit `PT_LOAD`, `PT_DYNAMIC`, and `PT_NOTE` program headers.
- Exported ABI symbols include `__kernel_rt_sigreturn`, `__kernel_gettimeofday`, `__kernel_clock_gettime`, `__kernel_clock_getres`, and `__kernel_getrandom`.
- `VDSO_sigtramp = __kernel_rt_sigreturn` exposes the sigreturn entry to the kernel.

## Control Flow
- Linker-script flow places ELF metadata first, discards unsupported note/property sections, emits executable `.text`, alternative instruction metadata, relocation data, then read-only data.
- Explicitly discards writable sections, BSS, and unwind frame sections so the vDSO remains a compact read/execute ELF image.

## Dependencies
- Depends on vDSO datapage/vvar macros, arm64 page-size definitions, and generic ELF-detail helpers from `asm-generic/vmlinux.lds.h`.

## Integration Points
- Consumed by the vDSO Makefile to link `vdso.so.dbg`.
- The kernel-side mapping logic in `vdso.c` assumes this script yields a single read/execute load segment plus supporting metadata.

## Risks
- Exported symbol set is the userspace ABI; accidental additions or removals change visible interfaces.
- The `/DISCARD/` rules intentionally drop `.note.gnu.property` because its alignment conflicts with vDSO notes.
- Multiple placement and padding assumptions feed directly into runtime mapping and verification.

## Test/Build Signals
- Explicit program headers and symbol version block are strong ELF ABI signals.
- The script’s fill value `=0xd503201f` for `.text` reflects arm64 NOP padding, useful when inspecting binaries.
