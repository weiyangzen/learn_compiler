# Research: sources/llvm-project/bolt/include/bolt/Passes/Aligner.h

## Purpose
`Aligner.h` declares a pass that assigns alignment to functions and basic blocks for performance. It uses profile and instruction-size information to choose alignment while recording statistics about alignment usage and aligned block execution counts.

## Important APIs and Data Structures
`AlignerPass` derives from `BinaryFunctionPass`. It stores `AlignHistogram`, an `RWMutex` protecting that histogram, and atomic `AlignedBlocksCount`. The private `alignBlocks` helper takes a `BinaryFunction` and `MCCodeEmitter`. The pass exposes `getName` and `runOnFunctions`.

## Control Flow
`runOnFunctions` iterates over binary functions, likely in parallel, and calls `alignBlocks` with an emitter so block sizes and padding decisions can be estimated. Statistics are aggregated through atomics and the mutex-protected histogram.

## Dependencies
The header depends on `BinaryPasses.h`, LLVM `RWMutex`, atomic counters, and MC code emission through the private helper signature.

## Integration Points
The pass consumes profile data in `BinaryFunction`/basic blocks and instruction encoding sizes from MC. It affects final layout and code emission by setting alignment properties that later padding/emission code observes.

## Risks
Over-alignment can increase code size and harm cache locality; under-alignment can miss performance opportunities. Parallel statistic updates require correct locking. MC code emitter access may not be thread-safe unless callers provide safe usage.

## Test and Build Signals
Signals include alignment-option tests, profile-guided layout tests, and emitted assembly/object checks for padding. Runtime metrics should show reasonable histogram and aligned block counts. Build failures can follow pass interface or MC emitter type changes.
