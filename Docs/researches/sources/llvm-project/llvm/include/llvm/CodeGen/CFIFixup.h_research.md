# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CFIFixup.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CFIFixup.h`
- Purpose: declares the legacy pass-manager `CFIFixup` machine pass for inserting CFI remember/restore style fixups.
- Important symbols: `CFIFixup : MachineFunctionPass`, static `ID`, `getAnalysisUsage()` preserving all analyses, `runOnMachineFunction`.
- Dependencies: legacy PM headers `MachineFunctionPass.h` and `InitializePasses.h`.
- Integration role: late machine pass hook for unwinding/debug-frame correctness without advertising transformations to analyses.
- Risks: legacy PM only; preservation claim means implementations must avoid invalidating machine analyses.
- Study notes: header shows this pass is intended as a non-structural fixup layer.
