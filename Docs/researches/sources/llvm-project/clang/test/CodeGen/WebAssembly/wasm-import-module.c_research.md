# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-module.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-module.c`
- Purpose/config: Tests lowering of `__attribute__((import_module("bar")))` on a WebAssembly declaration. `call()` invokes `foo()`, and the IR declaration should carry `"wasm-import-module"="bar"`.
- Integration/risks/study notes: This is an attribute emission test only; it does not combine with `import_name` or definition-side behavior. Useful as the module-side half of wasm import annotation coverage.
