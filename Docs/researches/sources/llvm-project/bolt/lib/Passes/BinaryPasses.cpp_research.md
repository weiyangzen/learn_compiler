# Research: sources/llvm-project/bolt/lib/Passes/BinaryPasses.cpp

## Purpose
`BinaryPasses.cpp` implements a suite of BOLT binary-function passes and shared pass utilities. The file covers CFG normalization, unreachable-code deletion, basic-block reordering, branch fixups, output-function population, finalization, size checking, annotation lowering, MC-state cleanup, peepholes, conditional tail-call simplification, read-only-data load simplification, section assignment, profile/program statistics, instruction lowering, `rep ret` cleanup, memcpy rewrites, and NOP removal.

## Important APIs/Data Structures
- `BinaryFunctionPass::shouldOptimize` and `shouldPrint` provide common simple/CFG/ignored filters.
- CFG passes: `NormalizeCFG`, `EliminateUnreachableBlocks`, `FixupBranches`.
- Layout pass: `ReorderBasicBlocks` with `LayoutType` options and `ReorderAlgorithm` implementations.
- Emission/setup passes: `PopulateOutputFunctions`, `FinalizeFunctions`, `CheckLargeFunctions`, `AssignSections`, `CleanMCState`, `LowerAnnotations`.
- Optimization passes: `SimplifyConditionalTailCalls`, `ShortenInstructions`, `Peepholes`, `SimplifyRODataLoads`, `InstructionLowering`, `StripRepRet`, `InlineMemcpy`, `SpecializeMemcpy1`, `RemoveNops`.
- Reporting passes: `PrintProfileStats` and `PrintProgramStats`.
- Numerous command-line options control thresholds, reporting, peephole selection, stale-profile tolerance, and layout algorithms.

## Control Flow
Most passes iterate `BC.getBinaryFunctions()` either directly or through `ParallelUtilities`. CFG normalization removes empty non-entry/non-landing-pad blocks and merges duplicate edges. UCE marks unreachable blocks and erases invalid ones. Reordering chooses reverse, TSP, ext-TSP, cache, branch, or cluster-shuffle algorithms based on profile and thresholds. Peepholes patch double jumps, tail-call traps, and duplicate conditional successors. Conditional tail-call simplification rewrites eligible branch-to-tail-call hammocks into conditional tail calls and then removes newly dead blocks. Reporting passes aggregate profile validity, density, stale-profile, call-count, dyno-stat, unknown-control-flow, and layout-quality signals.

## Dependencies
The file depends heavily on `BinaryFunction`, `BinaryBasicBlock`, `FunctionLayout`, `BinaryContext`, `MCPlusBuilder`, `ParallelUtilities`, `ReorderAlgorithm`, `ReorderFunctions`, and LLVM support containers/formatting/command-line APIs.

## Integration Points
This file is central to the BOLT optimization pipeline. It prepares CFG canonical form for later passes, adjusts layouts used by emission, assigns output sections, finalizes unwind/EH state, gathers user-facing diagnostics, and performs late target-specific instruction cleanups. Many other pass files rely on the common `BinaryFunctionPass` filtering behavior and command-line options declared here.

## Risks
- The file mixes many independent passes, so option interactions matter: stale-profile thresholds, block reordering, hot/cold sections, and peepholes can affect later passes.
- Several transforms rely on accurate CFG/profile data and `analyzeBranch` success; unusual branches and jump tables are conservatively skipped.
- Some passes are architecture-gated (`x86`, `AArch64`) while others operate broadly; missing gates can create target-specific failures.
- Parallel passes mutate per-function state and sometimes shared counters, requiring atomics or locks.
- Fatal errors can be raised for stale profile thresholds or finalization failures.

## Test/Build Signals
Tests should cover each option-controlled pass independently and in realistic pipelines: CFG cleanup, duplicate-edge branch fixing, layout algorithm selection, stale-profile reporting/fatal thresholds, section assignment in relocation mode, CFI finalization errors, peephole results, SCTC profile annotations, rodata load replacement, memcpy inline/specialization, and NOP annotation removal. The file is built into `LLVMBOLTPasses`.
