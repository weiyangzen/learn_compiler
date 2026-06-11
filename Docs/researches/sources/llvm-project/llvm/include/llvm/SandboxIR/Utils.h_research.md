# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Utils.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Utils.h`
Purpose: grab-bag of analysis and inspection helpers for SandboxIR values/instructions.

Important symbols/configuration: `getExpectedType` and `getExpectedValue` normalize store/return behavior; `getMemInstructionBase` unwraps underlying objects for loads/stores; `getNumBits` overloads use `DataLayout`; `memoryLocationGetOrNone`, `getPointerDiffInBytes`, `atLowerAddress`, `aliasAnalysisGetModRefInfo`, and `verifyFunction` bridge LLVM analysis APIs.

Dependencies: relies on LLVM AliasAnalysis, LoopAccessAnalysis, MemoryLocation, ScalarEvolution, ValueTracking, Verifier; SandboxIR `Function` and `Instruction`.

Integration role: convenience layer for passes and analyses that need common LLVM analysis queries without constantly unwrapping `Val`.

Risks: templates are restricted to `LoadInst`/`StoreInst` through `static_assert`. `getPointerDiffInBytes` returns `false` when underlying objects differ, exploiting implicit conversion to `std::optional<int>`; it works but is stylistically fragile. These helpers expose LLVM analysis semantics directly, so SandboxIR-specific multi-instruction abstractions may still need special handling.

Study notes: `getExpectedType/Value` are important when writing generic width/type logic over side-effecting instructions.
