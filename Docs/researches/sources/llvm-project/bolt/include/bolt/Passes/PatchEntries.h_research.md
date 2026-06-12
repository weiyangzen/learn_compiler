# Research: sources/llvm-project/bolt/include/bolt/Passes/PatchEntries.h

## Purpose
Declares a pass that patches original function entry points. This supports redirecting execution from original code locations to BOLT-emitted function bodies when needed.

## Important APIs/Data Structures
`PatchEntries` derives from `BinaryFunctionPass`, has `PatchThreshold` set to 128 bytes, and a private `Patch` record containing an `MCSymbol` and address. It exposes `getName()` as `patch-entries` and `runOnFunctions()`.

## Control Flow
The pass determines which original entries need patching, may skip functions below the threshold when possible, builds patch records, and applies entry-point patching globally.

## Dependencies
Depends on `BinaryPasses.h`, original function addresses/symbols, emitted symbol destinations, and target-specific patch sequence generation.

## Integration Points
Runs in the rewrite pipeline where original code and new code coexist. It affects binary entry redirection and must coordinate with relocations, symbol tables, and emitted function layout.

## Risks
Small functions below patch size requirements may not have enough bytes for a safe patch. Incorrect patch targets can redirect all callers incorrectly, and partial patching can leave mixed old/new execution paths.

## Test/Build Signals
Signals include generated patch records for eligible functions, skipped small functions when intended, and execution entering BOLT-generated code through original function addresses.
