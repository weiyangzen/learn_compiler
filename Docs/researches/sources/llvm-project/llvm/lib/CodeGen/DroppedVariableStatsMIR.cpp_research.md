# Research: sources/llvm-project/llvm/lib/CodeGen/DroppedVariableStatsMIR.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/DroppedVariableStatsMIR.cpp`
- Purpose: gathers before/after MIR debug-variable presence around passes and computes “dropped variable” statistics for machine functions.
- Important symbols: `runBeforePass`, `runAfterPass`, `runOnMachineFunction`, `calculateDroppedVarStatsOnMachineFunction`, `visitEveryInstruction`, and `visitEveryDebugRecord`.
- Dependencies: `MachineFunction`, MIR debug instructions (`isDebugInstr`, `isDebugValueLike`, `getDebugVariable`, `getDebugLoc`), and inherited bookkeeping utilities such as `DebugVariablesStack`, `populateVarIDSetAndInlinedMap`, `updateDroppedCount`, and `calculateDroppedStatsAndPrint`.
- Integration role: intended as pass instrumentation, not transformation. It snapshots debug variable records around each MIR pass except `"Debug Variable Analysis"` and attributes losses to the pass name.
- Risks: stats quality depends on debug locations/scopes being present and on the external helper stack being correctly set up and cleaned up per pass. The code only inspects MIR-visible debug records and instruction debug locs.
- Study notes: `visitEveryInstruction` searches non-debug instructions for matching scopes/inlined-at chains, while `visitEveryDebugRecord` collects the DBG_VALUE-like baseline; this split explains how “dropped” is inferred rather than directly observed.
