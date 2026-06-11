# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-export-name.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-export-name.c`
- Purpose/config: Tests WebAssembly `export_name` attribute lowering under `wasm32-unknown-unknown-wasm`. `foo` is declared with `__attribute__((export_name("bar")))` and defined normally.
- Integration/risks/study notes: Checks two integration effects: `foo` is retained in `@llvm.used`, and the function attributes include `"wasm-export-name"="bar"`. Good study note for attribute-to-IR metadata mapping; scope is declaration/definition lowering only, not linker/export behavior.
