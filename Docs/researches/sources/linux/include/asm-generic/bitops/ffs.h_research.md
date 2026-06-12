# Research: sources/linux/include/asm-generic/bitops/ffs.h

## Purpose
Implements generic `ffs`, returning the one-based index of the least significant set bit in an integer, or zero for input zero.

## Important APIs/Data Structures
Defines `generic_ffs(int x)` and maps `ffs(x)` to it unless `__HAVE_ARCH_FFS` is defined.

## Control Flow
The function returns zero immediately for `x == 0`; otherwise it shifts by 16, 8, 4, 2, and 1 while accumulating a one-based result.

## Dependencies
Uses only basic C integer operations and kernel const attributes.

## Integration Points
Used by generic bitops and many kernel subsystems that need POSIX-style first-set-bit behavior.

## Risks
Semantics differ from `__ffs`: zero is allowed and positions are one-based. Architecture overrides must preserve that contract.

## Test/Build Signals
Bitops tests should check zero, bit 0, bit 31, and multi-bit values for correct one-based positions.
