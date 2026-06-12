# Research: sources/linux/include/asm-generic/bitops/builtin-ffs.h

## Purpose
Maps the standard one-based `ffs` operation to the compiler builtin implementation.

## Important APIs/Data Structures
Defines `ffs(x)` as `__builtin_ffs(x)`. Unlike `__ffs`, this API returns zero for input zero and otherwise a one-based bit position.

## Control Flow
No custom flow is present; calls expand to the compiler builtin.

## Dependencies
Requires compiler support for `__builtin_ffs`.

## Integration Points
Used by architectures or generic bitops configurations that rely on compiler-provided bit scanning.

## Risks
Callers must distinguish `ffs` one-based semantics from `__ffs` zero-based semantics. Type promotion follows compiler builtin rules for `int`.

## Test/Build Signals
Bitops tests should check zero input, bit 0, and higher bit positions to verify one-based results.
