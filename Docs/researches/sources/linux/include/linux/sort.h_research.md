# Research: sources/linux/include/linux/sort.h

## Purpose
This header declares generic in-kernel array sorting helpers and a compact integer comparison macro.

## Important APIs/data structures
`cmp_int(l, r)` returns a three-way comparison result without subtraction overflow. `sort()` and `sort_r()` sort arrays with caller-provided comparison and optional swap functions. `sort_nonatomic()` and `sort_r_nonatomic()` are variants intended for contexts where periodic rescheduling is allowed.

## Control flow
Callers pass a base pointer, element count, element size, comparison callback, optional swap callback, and optional private data. The implementation lives elsewhere; this header only defines the callable surface.

## Dependencies
It depends on `linux/types.h`, which supplies `size_t` and the comparison/swap function typedefs referenced by the prototypes.

## Integration points
Any kernel subsystem needing in-place sorting can use this API, with the nonatomic variants serving longer operations that should not monopolize CPU time.

## Risks
Callbacks must match the element layout and comparison contract. Calling nonatomic variants from atomic context would be invalid if the implementation reschedules. Passing a bad element size or comparator can corrupt memory or produce unstable results.

## Test/build signals
Build signals include correct callback typedef visibility. Runtime signals include sorted output and comparator behavior that returns negative, zero, or positive consistently.
