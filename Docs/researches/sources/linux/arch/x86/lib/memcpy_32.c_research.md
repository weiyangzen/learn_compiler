# Research: sources/linux/arch/x86/lib/memcpy_32.c

## Purpose
Provides exported 32-bit x86 C wrappers for `memcpy` and `memset` that forward to the architecture-specific low-level implementations.

## Important APIs/Data Structures
- Exports `memcpy` and `memset`.
- Each wrapper calls `__memcpy` or `__memset`, leaving `memmove` undefined locally so the assembly implementation remains separate.

## Control Flow
- Both functions are trivial one-call trampolines that return the underlying helper’s result.

## Dependencies
- Includes `linux/string.h` and `linux/export.h`.
- Depends on low-level symbols `__memcpy` and `__memset` provided elsewhere in the x86 string implementation.

## Integration Points
- Built on 32-bit x86 via the Makefile.
- Supplies the canonical exported C symbol names even if the optimized implementation lives in assembly or compiler builtins.

## Risks
- Thin wrappers rely completely on backend symbol correctness and calling-convention compatibility.
- Because these are exported generic names, accidental ABI mismatch has wide blast radius.

## Test/Build Signals
- Link success against `__memcpy`/`__memset` is the main build check.
- Runtime correctness is covered indirectly by pervasive libc-style kernel memory operations.
