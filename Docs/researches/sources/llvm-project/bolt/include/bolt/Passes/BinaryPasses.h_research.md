# Research: sources/llvm-project/bolt/include/bolt/Passes/BinaryPasses.h

## Purpose
`BinaryPasses.h` declares the base class and many core BOLT binary-function passes. These passes normalize CFGs, reorder blocks, fix branches, finalize functions, lower annotations, clean MC state, simplify tail calls, shorten instructions, run peepholes, simplify read-only data loads, assign sections, print profile/program stats, lower target instructions, strip REP returns, inline/specialize memcpy, and remove nops.

## Important APIs and Data Structures
`BinaryFunctionPass` defines the shared pass contract: `getName`, `printPass`, `shouldOptimize`, `shouldPrint`, and `runOnFunctions`. Utility passes include `DynoStatsSetPass` and `DynoStatsPrintPass`.

Major pass classes include `NormalizeCFG`, `EliminateUnreachableBlocks`, `ReorderBasicBlocks` with `LayoutType`, `FixupBranches`, `PopulateOutputFunctions`, `FinalizeFunctions`, `CheckLargeFunctions`, `LowerAnnotations`, `CleanMCState`, `SimplifyConditionalTailCalls`, `ShortenInstructions`, `Peepholes` with `PeepholeOpts`, `SimplifyRODataLoads`, `AssignSections`, `PrintProfileStats`, `PrintProgramStats`, `InstructionLowering`, `StripRepRet`, `InlineMemcpy`, `SpecializeMemcpy1`, and `RemoveNops`. `FrameOptimizationType` defines frame-optimization policy.

## Control Flow
The pass manager calls `runOnFunctions` for each pass. Individual passes may filter through `shouldOptimize`, mutate functions, record modified-function sets, and use `shouldPrint` to request post-pass function dumps. Several passes keep counters for static and dynamic effects. Dyno stats passes snapshot and compare program-wide stats through `DynoStats`.

## Dependencies
The header depends on `BinaryContext`, `BinaryFunction`, `DynoStats`, `BoltAddressTranslation`, LLVM command-line support, atomics, sets, strings, and unordered sets.

## Integration Points
This file is the main public pass registry surface for BOLT's function-level optimization pipeline. It depends on target behavior through `MCPlusBuilder`, CFG and layout through `BinaryFunction`/`BinaryBasicBlock`, profile information, and final emission requirements. Other pass headers derive from the same base class.

## Risks
Pass ordering is critical: CFG normalization, branch fixups, annotation lowering, CFI finalization, and MC cleanup must happen in compatible order. Several passes rely on profile quality and CFG correctness. Some transformations remove blocks or rewrite branches, so stale successor data or annotations can cascade into later passes. Counter fields are a mix of atomic and non-atomic depending on expected execution model.

## Test and Build Signals
Signals include broad BOLT pass-pipeline tests, profile-guided layout tests, CFG correctness tests, branch-fixup tests, annotation lowering tests, and dynostats output. Build failures may follow changes to pass manager expectations, `BinaryContext`, `BinaryFunction`, or profile/BAT types.
