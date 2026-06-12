# Research: sources/llvm-project/bolt/include/bolt/Passes/SplitFunctions.h

## Purpose
Declares function splitting into multiple fragments, typically separating hot and cold code. It also handles exception-handling trampolines so landing pads remain reachable from thrower fragments.

## Important APIs/Data Structures
`SplitStrategy` abstracts split policy with `canSplit`, `compactFragments`, and `fragment` over block ranges. `SplitFunctions` declares `splitFunction()`, `TrampolineKey`, `TrampolineSetType`, EH trampoline creation/merge helpers, and atomic byte counters for hot/cold split sizes.

## Control Flow
`runOnFunctions()` selects a strategy, checks `shouldOptimize()`, applies `splitFunction()` to partition block layout into fragments, creates EH trampolines where landing pads cross fragments, and merges trampoline layout information as needed.

## Dependencies
Depends on `FunctionLayout`, `BinaryPasses.h`, LLVM hashing/command-line support, BOLT block order and fragment numbering, and exception handling metadata.

## Integration Points
Feeds emitted hot/cold function sections and interacts with long-jump insertion, pointer-auth CFI fixup, and profile-guided layout. EH trampolines preserve semantics across fragments.

## Risks
Incorrect fragmentation can break fallthrough, landing pad placement, or branch reachability. Trampoline keys must distinguish source fragment and target symbol to avoid collisions.

## Test/Build Signals
Signals include hot/cold split byte counters, valid fragment layouts, EH paths using trampolines when needed, and correct `shouldOptimize()` filtering of unsuitable functions.
