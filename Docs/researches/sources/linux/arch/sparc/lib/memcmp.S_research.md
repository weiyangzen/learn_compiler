# Research: sources/linux/arch/sparc/lib/memcmp.S

## Purpose
Small hand-written `memcmp` implementation for SPARC.

## Important APIs/Data Structures
- Public entry point: `memcmp`.
- The implementation is intentionally minimal: byte loads, subtraction, and an early exit on the first mismatch.

## Control Flow
The routine returns immediately for zero length, otherwise compares one byte from each buffer per iteration, decrements the length, and stops as soon as the byte difference is non-zero.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/asm.h`. Build-visible context: `lib-y                 += memscan_$(BITS).o memcmp.o strncmp_$(BITS).o`

## Integration Points
This is the architecture implementation of the standard memory-compare primitive.

## Risks
Performance is the obvious tradeoff; the implementation is simple and correct-looking, but there is no word-at-a-time optimization here.

## Test/Build Signals
The source is 30 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
