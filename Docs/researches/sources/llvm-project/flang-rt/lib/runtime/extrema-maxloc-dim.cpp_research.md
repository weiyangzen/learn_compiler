# Research: sources/llvm-project/flang-rt/lib/runtime/extrema-maxloc-dim.cpp

## Purpose
Defines the ABI entry point for `MAXLOC` with a `DIM=` argument.

## Important APIs/Data Structures
Exports `RTDEF(MaxlocDim)(Descriptor &result, const Descriptor &x, int kind, int dim, const char *source, int line, const Descriptor *mask, bool back)`.

## Control Flow
The entry point immediately delegates to `TypedPartialMaxOrMinLoc<true>`, passing the intrinsic name, descriptors, result integer kind, dimension, mask, source location, and `BACK` flag.

## Dependencies
Includes `extrema.h`, which supplies all descriptor validation, type dispatch, accumulator behavior, and partial-reduction result construction.

## Integration Points
Frontend lowering for `MAXLOC(array, DIM=...)` calls this symbol. It shares implementation with `MINLOC` and total `MAXLOC` through the templates in `extrema.h`.

## Risks
The wrapper is small, so the main risk is ABI/signature drift or passing the wrong template boolean/name. Incorrect `BACK`, `DIM`, or `kind` propagation would silently change intrinsic semantics.

## Test/Build Signals
Build should instantiate the template through this translation unit. Tests should include `MAXLOC` with `DIM`, masks, scalar false masks, `BACK=.true.`, multiple result integer kinds, and arrays with ties.
