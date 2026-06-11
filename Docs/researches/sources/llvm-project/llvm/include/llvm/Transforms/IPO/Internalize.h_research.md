# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/Internalize.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Internalize.h`
- Purpose: internalization pass API for changing externally visible globals/functions to internal when a preservation callback says that is safe.
- Important symbols: `InternalizePass`, nested `ComdatInfo`, `MustPreserveGV`, `AlwaysPreserved`, `internalizeModule` helper overload.
- Dependencies/integration: module pass using a client callback plus comdat-awareness; has wasm-specific state via `IsWasm`.
- Risks/study notes: comdat handling is explicitly important because internalizing one member can be illegal if any comdat member remains externally visible. The helper function makes this easy to call from non-pass code.
