# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-externref.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-externref.c`
- Purpose/config: WebAssembly CodeGen test for `__externref_t` table builtins under `wasm32` with `+reference-types`; `RUN` pipes LLVM IR through `opt -passes=mem2reg` and checks exact intrinsic lowering. Important symbols are zero-length globals `table`, `const_table`, `other_table` and wrappers around `__builtin_wasm_table_get/set/size/grow/fill/copy`.
- Integration/risks/study notes: Verifies mapping to `llvm.wasm.table.*` externref intrinsics and the expected address spaces (`addrspace(1)` for tables, `addrspace(10)` for externref values), including `const`-qualified parameters. Coverage is intentionally structural, not behavioral; note the slightly non-obvious `table.copy` operand order in IR and that `const_table` still lowers to a mutable table-set intrinsic call.
