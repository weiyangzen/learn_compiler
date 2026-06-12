# Research: sources/llvm-project/compiler-rt/lib/builtins/comparesf2.c

## Purpose
Implements single precision soft-float comparison entry points for ordered less/equal and greater/equal predicates, including unordered NaN handling.

## Important APIs/Data Structures
Exports `__lesf2`, `__gesf2`, `__unordsf2` plus ARM EABI unordered compare aliases. The file defines `SINGLE_PRECISION` before including `fp_compare_impl.inc`, which supplies `__leXf2__`, `__geXf2__`, and `__unordXf2__` over the precision-specific `fp_t` representation.

## Control Flow
Each public wrapper forwards to the shared compare implementation. The included logic examines exponent/significand encodings, detects NaNs as unordered, handles signed zero equivalence, and returns the libgcc comparison codes expected by generated code.

## Dependencies
Depends on `fp_lib.h` and the listed shared `fp_compare_impl.inc`. ARM EABI wrappers are conditionally compiled for single and double precision.

## Integration Points
Used by compiler-generated floating-point comparisons on soft-float targets and by ABI compatibility layers that expect libgcc comparison symbols.

## Risks
NaN and signed-zero behavior are the major risks. The return values differ by predicate family, so changing wrapper selection can invert generated branch behavior.

## Test/Build Signals
Build signal is successful compilation with `SINGLE_PRECISION` and the expected public symbols. Tests should include quiet/signaling NaNs, infinities, signed zeros, equal normals, and less/greater finite pairs.
