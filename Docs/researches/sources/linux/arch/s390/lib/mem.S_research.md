# Research: sources/linux/arch/s390/lib/mem.S

## Purpose
This assembly file implements optimized s390 memory primitives: `memmove`, `memset`, `memcpy`, and fixed-width `__memset16/32/64`.

## Important APIs/Data Structures
It defines `__memmove`/`memmove`, `__memset`/`memset`, `__memcpy`/`memcpy`, and `__memset16`, `__memset32`, `__memset64`. The implementation uses MVC/XC-based bulk operations and `BR_EX`/`GEN_BR_THUNK` mitigation-aware return paths from `<asm/nospec-insn.h>`.

## Control Flow
`__memmove` chooses forward or reverse copy depending on overlap. `__memset` splits into clear and fill paths, favoring `xc` for zeroing and repeated store-plus-MVC sequences for fill. `__memcpy` performs forward chunk copies only. The macro-generated fixed-width memset variants repeatedly seed one element and copy it across the remaining span.

## Dependencies
It depends on s390 assembly/linkage conventions, speculative-branch mitigation macros, and symbol-export machinery. The routines assume architecture-specific MVC/XC behavior and chunking semantics.

## Integration Points
These are fundamental architecture libc-style primitives used across the kernel. Exported symbols also make them available to modules and generic code paths that resolve to arch overrides.

## Risks
These routines are performance-critical and ubiquitous. Any off-by-one error, overlap mistake, or mitigation-related return-path bug would have system-wide impact. The specialized clear-vs-fill split in `__memset` also means unusual edge lengths deserve care.

## Test/Build Signals
They are core build artifacts in `arch/s390/lib`. Validation is mainly indirect through virtually every kernel subsystem, though generic kernel string/memory tests and boot stability give strong coverage.
