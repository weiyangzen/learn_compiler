# Research: sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-export.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-export.c`
Purpose: ensures WebAssembly export attributes survive redeclaration and are visible in AST dumps, with serialization coverage. Important symbols are `red`, `orange`, and `yellow`, each carrying `WebAssemblyExportNameAttr` plus implicit `UsedAttr`; later redeclarations must show inherited forms. This is ABI/binary-tooling relevant because export names affect emitted symbol linkage for Wasm.
