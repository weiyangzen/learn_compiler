# Research: sources/linux/arch/sparc/include/asm/kdebug.h

## Purpose
Architecture wrapper selecting the SPARC32 or SPARC64 kernel-debug definitions.

## Important APIs/Data Structures
- Includes `kdebug_64.h` or `kdebug_32.h`.
- No direct exports of its own.

## Control Flow
Compile-time dispatch selects the appropriate debug/trap definitions for the architecture.

## Dependencies
- Depends on target word size.

## Integration Points
Shared kernel debug call sites include this wrapper to access `enum die_val` and related helpers.

## Risks
Minimal locally; the real semantics live in the sub-headers.

## Test/Build Signals
Build signal is successful inclusion by debug and trap code for both SPARC variants.
