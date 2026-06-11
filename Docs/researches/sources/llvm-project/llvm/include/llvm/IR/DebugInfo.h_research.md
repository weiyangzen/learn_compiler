# Research: sources/llvm-project/llvm/include/llvm/IR/DebugInfo.h

Source group: `group-006199-0581b37ef751`
Grouped report: `Docs/researches/groups/group-006199-0581b37ef751_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DebugInfo.h`
- Purpose: declares higher-level debug-info utilities for querying, stripping, traversing, and transforming LLVM IR debug metadata, plus assignment-tracking support and a pass entry point.
- Important query helpers: `findDVRDeclares`, `findDVRValues`, `findDVRDeclareValues`, `findDbgUsers`, `findDbgValues`, `getDISubprogram`, and `getDebugValueLoc`.
- Mutation helpers: `StripDebugInfo`, `stripDebugInfo(Function&)`, `stripNonLineTableDebugInfo`, and `updateLoopMetadataDebugLocations` operate at module/function metadata cleanup or rewrite level.
- `DebugInfoFinder`: collects compile units, subprograms, global variable expressions, types, scopes, and macros reachable from a module/instruction. Internally it deduplicates via `NodesSeen` and walks compile units, scopes, imported entities, and macro trees.
- Assignment-tracking namespace `at`: exposes mappings between `DIAssignID`, `Instruction`, and `DbgVariableRecord`; supports deletion/RAUW/remapping, fragment-intersection calculation, and bulk tracking via `trackAssignments`.
- Important assignment types: `VarRecord` keys a variable by `DILocalVariable*` plus `DILocation*`; `StorageToVarsMap` maps `AllocaInst*` storage to tracked variables; `AssignmentInfo` models base alloca, bit offset, stored size, and whole-alloca detection using `DataLayout`.
- Pass integration: `AssignmentTrackingPass` is an `OptionalPassInfoMixin` with function- and module-level `run` entry points; `isAssignmentTrackingEnabled` checks the module flag that indicates the mode is active.
- Dependencies visible here: `DataLayout`, `IntrinsicInst`, `PassManager`, IR debug intrinsic classes, LLVM ADTs, and metadata nodes. This header bridges core IR utilities with newer assignment-tracking machinery.
- Risks: iterator invalidation is explicitly documented for `getAssignmentInsts`; assignment tracking depends on correct `DataLayout` size/offset reasoning; some comments note partial-variable handling is not fully generalized yet; stripping/downgrading debug info can intentionally discard type metadata.
- Study notes: this file splits cleanly into three layers: simple debug-record lookup, whole-module debug graph traversal/cleanup, and assignment tracking. The `at::calculateFragmentIntersect` and `AssignmentInfo` APIs are the key connection points to memory-layout reasoning.
