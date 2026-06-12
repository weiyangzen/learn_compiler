# Research: sources/llvm-project/bolt/include/bolt/Passes/ProfileQualityStats.h

## Purpose
Declares a reporting pass that measures input profile quality. It computes CFG continuity, call graph flow conservation, and intra-function CFG flow conservation over the hottest functions.

## Important APIs/Data Structures
`PrintProfileQualityStats` derives from `BinaryFunctionPass`, overrides `shouldOptimize()`, `getName()`, `shouldPrint()` returning false, and `runOnFunctions()`. The header documents percentile and top-N reporting knobs.

## Control Flow
`runOnFunctions()` selects hot functions, computes unreachable positive-count fractions, compares call counts with entry-block net outflow, computes per-block flow gaps, and reports percentile summaries plus optional verbose bucketed details.

## Dependencies
Depends on `BinaryPasses.h`, `BinaryContext`, profile counts on functions/blocks/edges, call graph information, and command-line options for top function count, percentile, and verbosity.

## Integration Points
Used after profile loading and count inference to assess whether later profile-guided layout optimizations are operating on coherent data.

## Risks
The pass reports diagnostics only; it does not repair the profile. Poor function selection or profiles lacking edge data can make statistics noisy, especially in no-LBR mode.

## Test/Build Signals
Signals include BOLT-INFO percentile lines, no function dumps because `shouldPrint()` is false, and improved reported gaps after profile repair or edge estimation passes.
