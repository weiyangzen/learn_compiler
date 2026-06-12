# Research: sources/linux/tools/perf/bench/mem-memcpy-x86-64-asm-def.h

## Purpose
This macro definition file lists the x86_64 assembly memcpy implementations exposed to the perf memory benchmark.

## Important APIs/Data Structures
- `MEMCPY_FN(memcpy_orig, mem_alloc, mem_free, "x86-64-unrolled", ...)` describes the unrolled kernel memcpy routine.
- `MEMCPY_FN(__memcpy, mem_alloc, mem_free, "x86-64-movsq", ...)` describes the movsq-based kernel memcpy routine.
- The file relies on the including context to define `MEMCPY_FN` appropriately.

## Control Flow
There is no direct control flow. Depending on the includer, the rows expand into prototypes or `struct function` initializers.

## Dependencies
The rows refer to `mem_alloc` and `mem_free` helpers from `mem-functions.c` and to assembly symbols provided by `mem-memcpy-x86-64-asm.S` via the included kernel assembly.

## Integration Points
Included by both `mem-memcpy-arch.h` for declarations and `mem-functions.c` for benchmark table entries.

## Risks
The symbol names must match the assembly output after wrapper macro remapping. Description strings are user-visible in `--function help`, so mismatches can mislead benchmark users.

## Test/Build Signals
Build signal is successful macro expansion in both declaration and initializer contexts. Runtime signal is that both named x86_64 memcpy variants can be selected by `--function`.
