# Research: sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-import.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-import.c`
Purpose: same shape as the export test, but for Wasm imports. Important symbols are `red`, `orange`, `yellow`, attributes `WebAssemblyImportNameAttr` and `WebAssemblyImportModuleAttr`, and the call site `calls()` that marks the decls used; redeclarations must inherit import metadata. Integration role: protects import ABI annotation propagation across redecls and serialization.
