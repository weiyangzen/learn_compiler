# Research: sources/llvm-project/clang/tools/cir-lsp-server/CMakeLists.txt

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/cir-lsp-server/CMakeLists.txt`
- Purpose: build recipe for the CIR language server.
- Important symbols/configuration: adds MLIR include directories, defines a large `LIBS` list, builds via `add_mlir_tool`, and links against CIR plus MLIR LSP/server infrastructure.
- Dependencies/integration: depends on generated MLIR headers in the build tree and Clang CIR libraries.
- Risks/study notes: mostly thin build glue; the explicit library list shows the tool is MLIR-first with CIR dialect extension.
