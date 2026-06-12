# Research: sources/linux/tools/perf/bench/mem-memset-x86-64-asm.S

## Purpose
This assembly wrapper imports the kernel x86_64 memset implementation into the perf userspace benchmark build.

## Important APIs/Data Structures
- Redefines `SYM_FUNC_START_LOCAL(name)` to make local kernel symbols globally visible for benchmarking.
- Renames `memset` to `MEMSET` to avoid hiding glibc's `memset()`.
- Defines compatibility macros `altinstr_replacement` and `globl`.
- Includes `../../arch/x86/lib/memset_64.S`.

## Control Flow
Runtime behavior is provided by the included kernel assembly. This wrapper only adapts the assembly source for userspace symbol/linkage constraints.

## Dependencies
The file depends on x86_64 assembly support, the kernel `memset_64.S` source at the relative path, and build rules that compile it only in compatible configurations.

## Integration Points
Assembly symbols from this file are listed in `mem-memset-x86-64-asm-def.h` and benchmarked through `mem-functions.c`.

## Risks
Changes in the included kernel assembly may require additional wrapper macros. The `.note.GNU-stack` section is important to prevent the linker from marking the stack executable.

## Test/Build Signals
Build signal is successful assembly and linkage of x86_64 memset benchmark symbols. Runtime signal is successful execution of x86_64 memset variants in the memory benchmark.
