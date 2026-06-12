# Research: sources/linux/arch/powerpc/lib/string.S

## Purpose
Provides three generic PowerPC assembly string primitives: `strncpy`, `strncmp`, and `memchr`. These are small, exported libc-style helpers used by kernel code on platforms that select this implementation.

## Important APIs/Data Structures
Exports `_GLOBAL(strncpy)`, `_GLOBAL(strncmp)`, and `_GLOBAL(memchr)` with `EXPORT_SYMBOL`. The routines use CTR-based loops, byte loads/stores, and `IFETCH_ALIGN_BYTES` alignment directives for fetch-friendly loop bodies.

## Control Flow
`strncpy` copies until count exhaustion or a NUL byte, then explicitly zero-fills the remainder. `strncmp` walks both strings together until a mismatch, a terminating NUL, or the count reaches zero. `memchr` scans one byte at a time and returns either the matching address or zero.

## Dependencies
Depends on PowerPC assembly macros from `asm/ppc_asm.h`, cache alignment constants from `asm/cache.h`, and the kernel export infrastructure.

## Integration Points
These symbols are consumed as architecture overrides for common string operations. They sit underneath generic kernel callers rather than owning higher-level policy.

## Risks
All three routines are handwritten assembly, so off-by-one, condition-register, or calling-convention mistakes would be severe and hard to debug. `strncpy` intentionally preserves libc zero-fill behavior, which is correct here but easy to forget during future optimizations.

## Test/Build Signals
The `EXPORT_SYMBOL` lines are the main build/integration signal. No file-local self-test is present in the listed subset.
