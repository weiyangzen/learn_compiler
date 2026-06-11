# Research: sources/llvm-project/llvm/lib/IR/DebugProgramInstruction.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/DebugProgramInstruction.cpp`
- Purpose: implements the new debug-record representation (`DbgRecord`, `DbgVariableRecord`, `DbgLabelRecord`) plus `DbgMarker` list management, and bridges records back to legacy `dbg_*` intrinsics.
- Important symbols: `DbgRecordParamRef<T>` wraps metadata-or-concrete refs; `DbgVariableRecord` encodes `Value`/`Declare`/`Assign`/`DeclareValue`; `DbgMarker` owns an intrusive list of records attached to an instruction or trailing block position.
- Dependencies/integration: relies on `DebugInfoMetadata`, `IntrinsicInst`, `DIArgList`, `ValueAsMetadata`, `BasicBlock` marker APIs, and `Intrinsic::getOrInsertDeclaration` to round-trip debug records into IR intrinsics.
- Risks: ownership is manual (`new`, `deleteRecord`, marker splicing), so marker/list invariants matter; many paths assume valid debug loc/module/subprogram; location replacement must handle `ValueAsMetadata`, `DIArgList`, empty `MDNode`, and special `dbg.assign` address semantics correctly.
- Study notes: this file is the core of LLVM’s “new dbg values” plumbing; pay attention to `location_ops`, `replaceVariableLocationOp`, `setKillLocation`, `createDebugIntrinsic`, and `DbgMarker::removeMarker`/`cloneDebugInfoFrom` for lifecycle and migration behavior.
