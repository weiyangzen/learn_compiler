# Research: sources/gcc/libiberty/ffs.c

## Purpose
Provides a fallback implementation of `ffs`, returning the position of the least significant set bit in an integer.

## Important APIs/Data Structures
Exports `ffs(int valu)`. There are no custom data structures.

## Control Flow
If the input is zero it returns `0`. Otherwise it right-shifts the value until bit 0 is set, counting positions starting from `1`.

## Dependencies
This file is self-contained and uses no headers beyond the implicit C runtime.

## Integration Points
Used on hosts that do not provide a system `ffs`, letting higher-level code rely on the standard interface.

## Risks
Behavior is straightforward, but it is scalar and not optimized compared with compiler builtins. Signed right-shift semantics are acceptable here because the loop stops on the first set low bit.

## Test/Build Signals
No self-test is present. The implementation is small enough that build-time substitution and external libc compatibility tests are the main signals.
