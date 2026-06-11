# Research: sources/llvm-project/llvm/include/llvm/IR/DebugProgramInstruction.h

Source group: `group-006200-1aa132d5d6f9`
Grouped report: `Docs/researches/groups/group-006200-1aa132d5d6f9_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DebugProgramInstruction.h`
Purpose: this header declares the non-intrinsic “debug record” representation for variable/label program positions. Instead of encoding debug events as `llvm.dbg.*` instructions, it stores them as `DbgRecord`s attached to per-instruction `DbgMarker`s.

Important symbols/configuration:
- `DbgRecordParamRef<T>` is a typed `TrackingMDNodeRef` wrapper designed to avoid including the large metadata header.
- `DbgRecord` is the polymorphism-without-vtable base. It stores `DebugLoc`, a `Kind`, and list-node linkage, and dispatches manually via `RecordKind`.
- `DbgLabelRecord` models `llvm.dbg.label`.
- `DbgVariableRecord` models variable records and is the heavy-weight type here.
  - `LocationType`: `Declare`, `Value`, `Assign`, `DeclareValue`
  - tracks variable/expression/address-expression metadata
  - supports both single-location and `DIArgList` multi-location forms
  - supports assign-specific fields: `DIAssignID`, address component, kill-address/location helpers
- `DbgMarker` owns the ordered `simple_ilist<DbgRecord>` for a single instruction position and provides move/clone/absorb/drop operations.
- `filterDbgVars` is a convenience adaptor over mixed `DbgRecord` lists.

Dependencies:
- Core IR containers and utilities: `ilist`, `Instruction`, `BasicBlock`, `SymbolTableListTraits`.
- Debug interfaces: `DebugLoc.h`, `DbgVariableFragmentInfo.h`, `DebugValueUser`-style behavior via inheritance in `DbgVariableRecord`.
- This file deliberately forward-declares most metadata classes to keep compile-time cost down.

Integration role:
- It is the bridge between classic intrinsic-based debug info and the newer marker/record representation.
- `DbgVariableRecord::createDebugIntrinsic` and `DbgRecord::createDebugIntrinsic` explicitly support round-tripping back to `llvm.dbg.*` intrinsics.
- `DbgMarker` gives instructions a separate ordered debug-event stream, which preserves debug record order even when instructions move or disappear.

Risks:
- The design depends on stable ordering of records around instructions; APIs like `InsertAtHead`, ranged absorption, and marker removal reflect that ordering sensitivity.
- Base-class manual dispatch means every new `DbgRecord` subclass must update all switch-like methods; omissions are easy and dangerous.
- Parsing constructors allow unresolved `MDNode*` placeholders; premature access can crash.
- `DbgVariableRecord` has several state modes (`dbg.value`, `dbg.declare`, `dbg.assign`, arg-list forms), so invalid field combinations are an easy source of bugs.

Study notes:
- The mental model is “debug records at positions” rather than “debug intrinsics as instructions”.
- For understanding current migration work, focus on `DbgMarker`, `DbgRecord`, and `DbgVariableRecord` creation/round-trip methods.
- The header comment is important: it explains why position storage and value storage were split and why ordering semantics still leak through the API.
