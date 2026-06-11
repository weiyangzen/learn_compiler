# Research: sources/llvm-project/llvm/lib/IR/DIBuilder.cpp

Source group: `group-006347-95aa81714d74`
Grouped report: `Docs/researches/groups/group-006347-95aa81714d74_research.md`

## `sources/llvm-project/llvm/lib/IR/DIBuilder.cpp`
Purpose: implements `DIBuilder`, LLVM’s stateful builder for debug metadata graphs and debug records, including compile units, types, scopes, imported entities, variables, macros, subprograms, and insertion of debug IR artifacts.

Important symbols/configuration:
- Constructor seeds builder state from an existing `DICompileUnit` (`EnumTypes`, retained types, globals, imported modules, macros).
- `trackIfUnresolved()` and `UnresolvedNodes` manage temporary/unresolved metadata until `finalize()`.
- `finalize()` is the key lifecycle boundary: flushes accumulated arrays back into the compile unit, finalizes subprogram retained nodes, resolves temp macro files, resolves remaining cycles, then disables unresolved-node mode.
- `getNonCompileUnitScope()` normalizes scopes because many metadata nodes cannot directly use a compile unit as lexical scope.
- Type/subprogram creation uses a mix of `get`, `getDistinct`, and `getTemporary`; this file decides when uniqueness vs distinct identity matters.
- New debug-record insertion path is prominent:
  - `insertDbgVariableRecord`
  - `insertDbgValueIntrinsic`
  - `insertDeclare`
  - `insertDeclareValue`
  - `insertDbgAssign`
  - `insertLabel`

Dependencies:
- Heavy dependence on debug metadata classes from `llvm/IR/DIBuilder.h`, `DebugInfo.h`, `DebugInfoMetadata.h`, plus `LLVMContextImpl` internals.
- Uses DWARF tags/constants from `llvm/BinaryFormat/Dwarf.h`.
- Uses IR objects (`Module`, `Constant`, `IRBuilder`, `BasicBlock`, `Instruction`) when debug metadata must be tied to actual IR.

Integration role:
- This is the central construction API for frontend-generated debug info and for passes that need to synthesize or preserve source-level metadata.
- It bridges metadata graph construction with actual IR placement, especially via `DbgVariableRecord`/`DbgLabelRecord`.
- It also preserves builder-side bookkeeping that raw `MDNode::get*` calls would not handle, such as retained nodes, imported-entity tracking, and temporary-node resolution.

Risks:
- `finalize()` is semantically required; skipping it leaves retained arrays, macros, and unresolved cycles in an incomplete state.
- Many functions rely on strict scope/subprogram invariants enforced by `assert`, especially for locals and inserted debug records.
- Temporary-node replacement is subtle: `replaceVTableHolder` and `replaceArrays` explicitly guard against orphaning self-referential cycles.
- Distinct vs uniqued vs temporary node selection affects identity, deduplication, and RAUW behavior; this file encodes those policy choices.
- Global/local retention behavior is stateful: whether a node is recorded in CU arrays or subprogram retained nodes depends on scope category and `AlwaysPreserve`.

Study notes:
- The file has two big themes: metadata graph construction and delayed finalization.
- Start with `finalize()`, `createCompileUnit()`, and the various `create*Type` / `createFunction` methods to understand data ownership.
- Then study the debug-record insertion helpers to see how metadata is attached to live IR in the newer record-based model.
