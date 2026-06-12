# Research: sources/llvm-project/bolt/include/bolt/Passes/ShrinkWrapping.h

## Purpose
Defines callee-saved register shrink wrapping and stack layout modification machinery. It moves callee-saved saves/restores out of hot prologues/epilogues into colder regions when profitable and updates stack accesses and CFI accordingly.

## Important APIs/Data Structures
`CalleeSavedAnalysis` annotates save/restore instructions and records CSR offsets/costs. `StackLayoutModifier` classifies stack regions, blacklists unsafe regions, schedules offset/CFI changes, and collapses or inserts stack slots. `ShrinkWrapping` owns worklists, CFI bookkeeping, register-use data, best save positions, stats, and insertion/deletion actions.

## Control Flow
The workflow computes CSR saves/restores, classifies uses, prunes unwanted registers, finds profitable save locations using dominance/frontier reasoning, schedules old spill removal and new save/restore insertion, updates stack layout/CFI, processes insertions/deletions, and folds identical split edges.

## Dependencies
Depends on `FrameAnalysis`, `DataflowInfoManager`, `StackPointerTracking`, `DominatorAnalysis`, `FrameIndexEntry`, MC CFI structures, target stack-access creation, and BOLT CFG mutation APIs.

## Integration Points
Invoked by `FrameOptimizerPass` for callee-saved spills. It consumes frame and dataflow analyses, writes MC annotations during analysis, updates function fragments/CFI, and reports aggregate stats through `printStats()`.

## Risks
This is a high-risk transformation: moving spills requires correct dominance, restore placement, stack-slot relocation, push/pop mode validation, and CFI repair. Unknown stack arithmetic or blacklisted regions must stop unsafe layout edits.

## Test/Build Signals
Signals include moved-spill stats, valid unwind/CFI after transformation, no stale annotations after destructors, and preserved register values on all exits including split critical edges and exception paths.
