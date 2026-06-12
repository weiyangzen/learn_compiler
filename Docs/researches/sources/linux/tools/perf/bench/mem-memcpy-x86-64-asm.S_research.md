# Research: sources/linux/tools/perf/bench/mem-memcpy-x86-64-asm.S

## Purpose
This assembly wrapper imports the kernel x86_64 memcpy implementation into the perf userspace benchmark build.

## Important APIs/Data Structures
- Redefines `SYM_FUNC_START_LOCAL(name)` so local kernel symbols become globally visible benchmark symbols.
- Renames `memcpy` to `MEMCPY` to avoid hiding glibc's `memcpy()`.
- Defines kernel assembly compatibility macros such as `altinstr_replacement`, `globl`, `_ASM_EXTABLE_FAULT`, and `_ASM_EXTABLE`.
- Includes `../../arch/x86/lib/memcpy_64.S`.

## Control Flow
Runtime control flow lives in the included kernel assembly routines. This wrapper only adapts symbol visibility and unsupported kernel assembly constructs for userspace assembly.

## Dependencies
The file depends on x86_64 assembly support and the kernel `memcpy_64.S` source being available at the relative path. It also depends on perf's build rules assembling this file only for compatible architectures.

## Integration Points
The symbols produced here are referenced by rows in `mem-memcpy-x86-64-asm-def.h` and benchmarked by `mem-functions.c`.

## Risks
Wrapper macros must remain compatible with the included kernel assembly. Changes to kernel assembly symbol names or required exception-table constructs can break the userspace build. The file explicitly emits `.note.GNU-stack` to avoid an executable stack; removing it would alter link security properties.

## Test/Build Signals
Build signal is successful assembly and linkage of x86_64 memcpy benchmark symbols. Runtime signal is successful execution of `x86-64-unrolled` and `x86-64-movsq` memcpy benchmark functions.
