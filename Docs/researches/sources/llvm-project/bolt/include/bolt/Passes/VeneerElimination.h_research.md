# Research: sources/llvm-project/bolt/include/bolt/Passes/VeneerElimination.h

## Purpose
Declares a veneer elimination pass. Veneers are small branch stubs, often inserted by linkers or for range extension, and the pass removes or bypasses them when BOLT can target the final destination directly.

## Important APIs/Data Structures
`VeneerElimination` derives from `BinaryFunctionPass`, exposes `getName()` as `veneer-elimination`, and declares `runOnFunctions(BinaryContext &)`. The header stores no extra state.

## Control Flow
The pass operates globally over functions and symbols, identifies veneer functions or blocks, rewrites callers to the veneer target when safe, and removes or ignores redundant veneer code.

## Dependencies
Depends on `BinaryPasses.h`, symbol/function metadata, target branch decoding, and relocation/call target rewriting support.

## Integration Points
Related to long-jump and linker-stub handling. It simplifies the call/branch graph before layout and optimization passes consume it.

## Risks
Some veneers may carry ABI, interworking, or range-extension semantics that cannot be removed blindly. Target recognition must distinguish simple veneers from real functions.

## Test/Build Signals
Signals include calls/branches retargeted away from veneer symbols, removed veneer functions where appropriate, and no branch-range or ABI regressions after emission.
