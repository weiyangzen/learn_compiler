# Research: sources/llvm-project/compiler-rt/lib/builtins/clear_cache.c

## Purpose
Implements `__clear_cache`, the compiler runtime hook used after code generation or trampoline writes to make instruction caches observe modified memory.

## Important APIs/Data Structures
Exports a cache-clear function over a `[start, end)` address range. The file contains platform branches for Darwin cache APIs, BSD sysarch/cacheflush calls, Linux syscalls, ARM-specific cacheflush numbers, and no-op paths where coherent caches make flushing unnecessary.

## Control Flow
Control flow is almost entirely preprocessor-selected. At runtime the chosen branch validates or casts the address range and invokes the OS or architecture cache-flush primitive.

## Dependencies
Depends on `int_lib.h` plus platform headers selected by macros, including Darwin `libkern/OSCacheControl.h`, BSD `machine/sysarch.h`, Linux syscall headers, and `unistd.h`.

## Integration Points
Called by JITs, nested function trampolines, sanitizer/runtime code, or compiler-generated sequences that modify executable memory.

## Risks
Wrong platform selection can leave stale instructions in the I-cache or call an unavailable syscall. Address range types must match OS APIs, especially on 32-bit versus 64-bit targets.

## Test/Build Signals
Build signals are successful compilation across platform branches. Runtime tests should write executable code or trampolines, call `__clear_cache`, and execute them on cache-incoherent targets.
