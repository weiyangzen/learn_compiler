# Research: sources/llvm-project/flang/include/flang/Support/MathOptionsBase.h

## Purpose
Defines a small header-only container for math optimization options exchanged between frontend, lowering, and code-generation helpers.

## Important APIs/Data Structures
`MathOptionsBase` has macro-generated getters and chainable setters for options listed in `MathOptionsBase.def`: FP contraction, no-infs, no-NaNs, approximate functions, no signed zeros, associative math, and reciprocal math.

## Control Flow
The constructor initializes each option to the default from the `.def` file. Setters assign bitfield-backed values and return `*this` for chaining.

## Dependencies
Depends only on `MathOptionsBase.def`. It intentionally avoids heavier dependencies.

## Integration Points
`CrossToolHelpers.h` uses this class to configure fast-math related pass-pipeline flags and LLVM function attributes. Frontend option processing can populate it before lowering.

## Risks
There are no range assertions in setters; callers must pass values fitting the generated bit width. Defaults affect numerical reproducibility.

## Test/Build Signals
Build coverage validates macro generation. Behavioral tests should check fast-math flag propagation and default math policy.
