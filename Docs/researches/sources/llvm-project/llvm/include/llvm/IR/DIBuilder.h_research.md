# Research: sources/llvm-project/llvm/include/llvm/IR/DIBuilder.h

Source group: `group-006199-0581b37ef751`
Grouped report: `Docs/researches/groups/group-006199-0581b37ef751_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DIBuilder.h`
- Purpose: declares `llvm::DIBuilder`, the main construction API for LLVM IR debug metadata and debug intrinsics (`dbg.declare`, `dbg.value`, `dbg.assign`, labels, subprogram/type metadata).
- Important state: `Module &M`, `LLVMContext &VMContext`, single `DICompileUnit *CUNode`, tracking containers for enums, retained types, subprograms, globals, imports, macros, unresolved nodes, and per-subprogram preserved metadata via `SubprogramTrackedNodes`.
- Important symbols: `finalize()` and `finalizeSubprogram()` gate deferred metadata completion; `trackIfUnresolved`, `replaceTemporary`, `replaceVTableHolder`, and `replaceArrays` show this API manages temporary/cyclic metadata graphs explicitly.
- API shape: the header is a large factory surface for DWARF-facing metadata classes (`DIFile`, `DIType` variants, `DISubprogram`, `DILocalVariable`, `DIGlobalVariableExpression`, `DIModule`, lexical scopes, imports, macros, template params, array/vector/subrange metadata).
- Debug-intrinsic integration: `insertDeclare`, `insertDeclareValue`, `insertDbgValueIntrinsic`, `insertDbgAssign`, and `insertLabel` connect metadata objects to IR instructions/records; `DbgInstPtr` abstracts over `Instruction*` and `DbgRecord*`.
- Dependencies visible here: `DebugInfoMetadata.h`, `TrackingMDRef.h`, `BinaryFormat/Dwarf.h`, LLVM ADT containers, and forward-declared IR classes. This file is tightly coupled to LLVM metadata node classes and DWARF encodings.
- Integration role: frontends and IR generators use this builder to attach source-language structure to IR while preserving metadata reachability and delayed resolution across compile units and subprograms.
- Risks: many APIs are overloaded on raw integers vs `Metadata*`, which matters for dynamic sizes/offsets; failure to call `finalize()`/`finalizeSubprogram()` or misuse of temporary nodes can leave unresolved/cyclic metadata; comments note preservation semantics, so adding locals after subprogram finalization is invalid.
- Study notes: read this as three subsystems: metadata factories, debug intrinsic insertion, and lifecycle/cycle management. The unresolved-node tracking and `TrackingMDNodeRef` usage are the main clues to how LLVM keeps self-referential debug graphs safe.
