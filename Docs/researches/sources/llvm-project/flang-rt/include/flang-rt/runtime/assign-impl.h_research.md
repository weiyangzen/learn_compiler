# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/assign-impl.h

## Purpose

`assign-impl.h` declares the implementation helper for assigning an allocated object from a `SOURCE=` specifier in a Fortran `ALLOCATE` statement.

## Important APIs/Data Structures

- `DoFromSourceAssign(Descriptor &, const Descriptor &, Terminator &, MemmoveFct)` copies or broadcasts source data into the allocation target.
- `Descriptor` represents destination and source objects.
- `Terminator` reports fatal runtime errors.
- The default `MemmoveFct` differs for host and device compilation.

## Control Flow

Callers pass the allocate-object descriptor and source descriptor after allocation. The implementation assigns elementwise when ranks differ as required by Fortran semantics, or copies corresponding objects when ranks match.

## Dependencies

It depends on freestanding runtime tools for `MemmoveFct` and wrapper functions, plus descriptor and terminator declarations.

## Integration Points

Allocation runtime entry points use this helper after storage creation when a `SOURCE=` appears. Device builds can substitute a device-safe memory move wrapper.

## Risks

Correct behavior depends on descriptor rank, shape, element size, and overlap handling. Rank mismatch broadcasting is semantically important and easy to regress.

## Test/Build Signals

Tests should cover scalar-to-array source assignment, same-rank array assignment, derived or character elements, and device compilation paths that use `MemmoveWrapper`.
