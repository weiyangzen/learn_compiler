# Research: sources/llvm-project/llvm/lib/CodeGen/AssignmentTrackingAnalysis.cpp

Source group: `group-006274-0eeea2220f69`
Grouped report: `Docs/researches/groups/group-006274-0eeea2220f69_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AssignmentTrackingAnalysis.cpp`
- **Purpose:** Builds `FunctionVarLocs` for assignment-tracking debug info by translating `dbg.assign`/`dbg.value` plus tagged/untagged memory effects into normalized variable-location records, then repairing fragment coverage and pruning redundant defs.
- **Core structures:** `FunctionVarLocsBuilder` is the mutable staging area; `FunctionVarLocs::init` compacts it into indexed storage. `VarLocInsertPt` abstracts insertion before either an `Instruction` or `DbgRecord`.
- **Main analyses:** `AssignmentTrackingLowering` performs forward dataflow over per-variable `BlockInfo` (`StackHomeValue`, `DebugValue`, `LiveLoc`) using join-semilattice logic for `LocKind` and `Assignment`. `MemLocFragmentFill` performs a second dataflow to reinsert missing memory fragments after partial overwrites.
- **Important helpers/config:** CLI flags `debug-ata-max-blocks`, `mem-loc-frag-fill`, `print-debug-ata`, `debug-ata-coalesce-frags`; stats `NumDefsScanned/Removed`, `NumWedgesScanned/Changed`. `walkToAllocaAndPrependOffsetDeref`, `getDerefOffsetInBytes`, `findVarsWithStackSlot`, and `buildOverlapMapAndRecordDeclares` are key normalization/discovery helpers.
- **Dependencies/integration:** Relies on LLVM debug IR types (`DbgVariableRecord`, `DIExpression`, `DIAssignID`), assignment-tracking utilities (`at::...` helpers), `LiveDebugValues` conventions, and target triple checks via `debuginfoShouldUseDebugInstrRef`. Exposed through both new PM (`DebugAssignmentTrackingAnalysis`) and legacy `FunctionPass`.
- **Behavioral edges/risks:** The code explicitly does not handle partial fragment overlaps well; unknown/untagged stores and escaping calls degrade to conservative `NoneOrPhi`/undef behavior; large CFGs trigger complete debug-info dropping; coalescing is gated because it can confuse `LiveDebugVariables`; several paths assume fragment/offset relationships that the comments mark as incomplete.
- **Study notes:** Read this file in three passes: builder/result layout, `AssignmentTrackingLowering` transfer/join rules, then `MemLocFragmentFill` interval surgery. The cleanup passes at the end (`removeRedundantDbgLocs*`, entry-block undef pruning) are important because correctness depends not just on producing defs, but on producing defs SelectionDAG and later debug passes tolerate.
