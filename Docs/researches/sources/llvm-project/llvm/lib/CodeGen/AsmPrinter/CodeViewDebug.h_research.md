# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/CodeViewDebug.h

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/CodeViewDebug.h`
- Purpose: declaration surface and state layout for the CodeView emitter.
- Important structures:
  - `LocalVarDef`: compact key describing how a local is materialized in CodeView def-range records; custom `DenseMapInfo` makes it usable as a map key.
  - `LocalVariable`, `CVGlobalVariable`, `InlineSite`, `LexicalBlock`, `JumpTableInfo`, `FunctionInfo`: persistent per-entity caches used while collecting then emitting debug records.
- Important state:
  - `TypeTable`, `TypeIndices`, `CompleteTypeIndices`, `DeferredCompleteTypes`: core type emission cache/dependency system.
  - `ScopeVariables`, `ScopeGlobals`, `FnDebugInfo`, `InlinedSubprograms`, `FileIdMap`, `ComdatDebugSections`: staging areas for later section emission.
  - `NextFuncId`, `CurrentSourceLanguage`, `TheCPU`, `CompilerInfoAsm`: module-wide CodeView configuration.
- Dependencies:
  - Inherits from `DebugHandlerBase`; relies on its label/range collection and lexical-scope analysis.
  - Includes CodeView, `DbgEntityHistoryCalculator`, jump-table info, and LLVM debug metadata types.
- Integration role:
  - Header shows the split between collection-time APIs (`collect*`, `recordLocalVariable`) and emission-time APIs (`emit*`, `begin/end*Record`).
  - Encodes the policy that symbol records prefer complete type indices while type records use incomplete ones to avoid cyclic graphs.
- Risks / edge cases:
  - A lot of correctness rests on caches keyed by `(DINode*, DIType*)`; bugs here would manifest as type aliasing or incorrect reuse.
  - `FunctionInfo` stores raw pointers to labels/scopes/subprogram metadata, so lifecycle assumptions must hold until end-of-module emission.
- Study notes:
  - This header is the map to the large `.cpp`; `FunctionInfo` and the type-cache members explain most of the implementation’s shape.
  - The custom `LocalVarDef` hashing/bitfield packing is ABI-sensitive and worth checking first when debugging local-range issues.
