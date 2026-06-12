# Research: sources/linux/include/asm-generic/bitops.h

## Purpose
Aggregates generic bit operation implementations into the standard asm bitops interface for architectures that use asm-generic fallbacks.

## Important APIs/Data Structures
Includes generic implementations for `__ffs`, `ffz`, `fls`, `__fls`, `fls64`, scheduler bitops, `ffs`, hweight, lock bitops, atomic and non-atomic bitops, little-endian bitops, and ext2 atomic bitops.

## Control Flow
No runtime flow is defined directly. Include order assembles the bitops API and enforces that this header is included through `linux/bitops.h` by checking `_LINUX_BITOPS_H`.

## Dependencies
Includes IRQ flags, compiler helpers, and `asm/barrier.h`, plus many `asm-generic/bitops/*` headers.

## Integration Points
Used by generic kernel code needing bit scanning, bit setting, atomic bit operations, bitmap helpers, filesystem bit operations, and scheduler masks.

## Risks
Include order matters because lower-level bitops depend on macros such as `BITS_PER_LONG`, `BIT_WORD`, and instrumentation wrappers. Architecture overrides must avoid conflicting definitions.

## Test/Build Signals
Build signal is successful inclusion via `linux/bitops.h`. Runtime signals include bitmap selftests, filesystem bitmap operations, scheduler masks, and atomic bitop stress.
