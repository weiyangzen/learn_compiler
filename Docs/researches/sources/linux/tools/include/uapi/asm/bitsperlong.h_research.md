# Research: sources/linux/tools/include/uapi/asm/bitsperlong.h

## Purpose

`uapi/asm/bitsperlong.h` is a tools forwarding header that selects an architecture-specific bits-per-long definition when known, otherwise falling back to the generic header.

## Important APIs and Data Structures

The important exported macros come from the selected include: `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG`.

## Control Flow

Preprocessor branches test architecture macros and include the matching `arch/*/include/uapi/asm/bitsperlong.h` for x86, powerpc, s390, sparc, mips, ia64, or alpha, with a generic fallback.

## Dependencies

The header depends on architecture UAPI headers in the source tree and `<asm-generic/bitsperlong.h>` for fallback.

## Integration Points

Generic UAPI headers such as `asm-generic/unistd.h` include `<asm/bitsperlong.h>` to determine word-size-sensitive syscall definitions.

## Risks

Architecture detection must match the compiler target. A wrong include changes syscall aliases and bitmask widths.

## Test and Build Signals

Signals include cross-architecture preprocessing checks, syscall table builds, and verification that fallback works for architectures without a specialized tools path.
