# Research: sources/linux/arch/sh/kernel/vsyscall/Makefile

## Purpose
- Builds the SH vsyscall/vDSO support objects and orchestrates the special link steps that turn trap stubs into embedded binary payloads.

## Important APIs/Data Structures
- Important build targets include `vsyscall.o`, `vsyscall-syscall.o`, `vsyscall-syms.o`, `vsyscall-trapa.so`, and `vsyscall-note.o`.

## Control Flow
- The make rules compile assembly stubs with custom flags, link `vsyscall-trapa.so`, embed it with `.incbin` into `vsyscall-syscall.o`, and generate a symbol table object for runtime mapping.

## Dependencies
- Depends on kbuild variables, linker scripts, and the assembly/linker sources in the same `vsyscall/` directory.
- Kbuild selection visible in this file includes: obj-y += vsyscall.o vsyscall-syscall.o vsyscall-syms.o; targets += vsyscall-trapa.o vsyscall-traps.so; targets += vsyscall-note.o vsyscall.lds vsyscall-dummy.o; LDFLAGS_vsyscall-syms.o := -r -R.

## Integration Points
- Supplies the objects consumed by `arch/sh/kernel/vsyscall/vsyscall.c` and the top-level SH kernel build.

## Risks
- The build is fragile around linker-script layout, binary embedding, and ABI-sensitive stub entry points.

## Test/Build Signals
- File size is 35 lines, which is a rough signal of maintenance complexity and review surface.
- The object lists and custom target rules are the main build signals; breakage will surface as link failures or missing `vsyscall_trapa_*` symbols.
