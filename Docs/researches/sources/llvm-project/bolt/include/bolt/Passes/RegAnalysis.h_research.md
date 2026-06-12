# Research: sources/llvm-project/bolt/include/bolt/Passes/RegAnalysis.h

## Purpose
Declares register-use and register-clobber analysis for binary functions and individual instructions. It summarizes function-level read/write behavior using the call graph so call instructions can be modeled more accurately.

## Important APIs/Data Structures
`RegAnalysis` owns maps from `BinaryFunction *` to killed and generated register bit vectors, analysis stats, a conservative strategy enum, and helper `beConservative()`. Public APIs query function used/clobbered registers and instruction used/clobbered registers.

## Control Flow
Construction receives `BinaryContext`, the function map, and a call graph. Function summaries are computed or retrieved for calls; instruction queries use target semantics and fall back to the configured conservative strategy when call targets or function behavior are unknown.

## Dependencies
Depends on LLVM `BitVector`, BOLT `BinaryFunction`, `BinaryFunctionCallGraph`, `BinaryContext`, and target register/instruction helpers.

## Integration Points
Feeds liveness, reaching definitions/uses, frame optimization, register reassignment, shrink wrapping, tail duplication propagation, and Stoke metadata generation.

## Risks
Unknown calls force conservative behavior; choosing `CLOBBERS_NONE` can be unsafe if used in transformations, while `CLOBBERS_ALL` can suppress optimizations. Call graph incompleteness directly affects precision.

## Test/Build Signals
Signals include meaningful stats from `printStats()`, expected clobber masks for calls with known callees, and conservative masks for unresolved call targets.
