# Research: sources/llvm-project/flang-rt/lib/runtime/findloc-dim.cpp

## Purpose
Defines the ABI entry point for `FINDLOC` with a `DIM=` argument.

## Important APIs/Data Structures
Exports `RTDEF(FindlocDim)(Descriptor &result, const Descriptor &x, const Descriptor &target, int kind, int dim, const char *source, int line, const Descriptor *mask, bool back)`.

## Control Flow
The wrapper validates source location through a `Terminator`, inspects source and target descriptor categories/kinds, then dispatches to the partial findloc helpers in `findloc.h` for numeric, logical, or character equality as appropriate.

## Dependencies
Includes `findloc.h`, which supplies equality policies, accumulators, type/kind dispatch, mask handling, and result construction.

## Integration Points
Used by frontend lowering of `FINDLOC(array, value, DIM=...)`. It shares accumulator behavior with total `FINDLOC` but returns one location component per result cell.

## Risks
Source and target type compatibility is nuanced, especially numeric cross-kind and complex/noncomplex equality. Incorrect dimensional result shaping or scalar-mask handling would break standard semantics.

## Test/Build Signals
Tests should cover dimensional searches over numeric, complex, character, and logical arrays; no-match zeros; `BACK`; masks; scalar masks; and result integer kinds.
