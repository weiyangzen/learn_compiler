# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-name.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-name.c`
- Purpose/config: Parallel test for `__attribute__((import_name("bar")))` on a WebAssembly declaration. The important check is the function declaration attribute `"wasm-import-name"="bar"`.
- Integration/risks/study notes: Narrow frontend-to-IR metadata test; together with the import-module file it documents the split between wasm module name and field name annotations. No behavioral or linker coverage.
