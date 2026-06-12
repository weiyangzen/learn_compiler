# Research: sources/llvm-project/bolt/lib/Passes/SplitFunctions.cpp

## Purpose
This file implements BOLT's `SplitFunctions` binary pass. It partitions a `BinaryFunction` layout into main, warm, cold, or numbered fragments so rarely executed code can be moved away from hot code, reducing hot text footprint and enabling hot/warm/cold layout strategies. It also handles exception-handling trampoline generation when split fragments would otherwise violate landing-pad placement requirements.

## Important APIs and Data Structures
The central pass methods are `SplitFunctions::runOnFunctions`, `SplitFunctions::splitFunction`, `createEHTrampolines`, and `mergeEHTrampolines`. The file defines several `SplitStrategy` implementations: `SplitProfile2`, `SplitCacheDirected`, `SplitRandom2`, `SplitRandomN`, and `SplitAll`.

Important data structures include `FunctionLayout`, `FunctionFragment`, `BinaryFunction::BasicBlockOrderType`, `FragmentNum`, and the trampoline mapping keyed by thrower fragment and landing-pad symbol. `SplitCacheDirected` additionally maintains global block indices, block sizes, block offsets, caller/callee vectors, and `SplitScore` records to choose hot/warm split points from jump and call distance scores.

## Control Flow
`runOnFunctions` exits unless `-split-functions` is enabled, validates Linux kernel reserved-space requirements, chooses a strategy from `opts::SplitStrategy`, then applies `splitFunction` through `ParallelUtilities::runOnEachFunction`. Random strategies force sequential execution so the RNG stream remains deterministic.

`splitFunction` first estimates original size on X86, marks non-outlineable blocks, runs the selected strategy, forces non-outlineable blocks back to the main fragment, optionally sorts cold blocks, normalizes fragment order, and compacts fragment numbers when the strategy allows it. If the function uses EH and is split, it computes landing-pad fragment metadata and may create trampoline blocks. On X86 it re-estimates emitted size and reverses the split if hot-size reduction does not beat the threshold. If final function order has already been selected, it calls `fixBranches` after layout changes.

`SplitCacheDirected` is more involved: its constructor computes emitted sizes and builds a call graph over output functions. For each function it tries candidate split indices, estimates post-split addresses, scores local calls, branch jumps, and cover calls, and selects the highest-scoring split that does not break the most likely successor path.

## Dependencies
The file depends on BOLT core layout and code-size APIs: `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `FunctionLayout`, `ParallelUtilities`, and target instruction helpers through `BC.MIB`. LLVM dependencies include command-line parsing, `SmallVector`, `DenseMap` use via included headers, sorting, formatting, and random utilities.

## Integration Points
This pass feeds later binary emission by setting `BinaryBasicBlock` fragment numbers and updating `FunctionLayout`. It uses `BinaryContext::calculateEmittedSize` both for profitability and cache-directed scoring. It interacts with EH metadata through landing-pad lists and `MCPlusBuilder` EH-info updates. It also depends on global options from `CommandLineOpts`, including execution-count thresholds, random seed, EH splitting policy, and split strategy.

## Risks
The highest-risk behavior is layout mutation around EH: wrong trampoline placement or stale EH annotations can corrupt unwinding. Cache-directed scoring temporarily mutates fragment numbers and output address ranges while estimating candidate splits, so stale layout state is a risk if invariants are not restored by later updates. Size profitability is X86-specific; other targets may split without the same reversal check. Linux kernel and AArch64 entry-point constraints show that target-specific addressability limits are important.

## Test and Build Signals
Build signals include successful compilation of `SplitFunctions.cpp` against `SplitFunctions.h` and BOLT core layout APIs. Runtime signals are `BOLT-INFO: splitting separates ...` summaries, warnings for deprecated `-split-functions=2/3`, and split reversal logs at higher verbosity. Useful tests would exercise profile-based cold splitting, CDSplit before and after function reordering, EH trampoline creation and rollback, random deterministic splitting with a fixed seed, Linux-kernel reserved-space failure, and AArch64 entry-point non-outlining.
