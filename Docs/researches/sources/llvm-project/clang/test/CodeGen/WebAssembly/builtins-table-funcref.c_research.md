# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-funcref.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-funcref.c`
- Purpose/config: Companion CodeGen test for function-reference tables, built with `wasm32` and `+reference-types`; defines `funcref_t` via `typedef void (*__funcref funcref_t)()` and checks lowering of table builtins on `table` and `other_table`.
- Integration/risks/study notes: Confirms Clang selects `llvm.wasm.table.get/set/grow/fill.funcref` and shared `llvm.wasm.table.size/copy`, using `addrspace(20)` for `funcref`. Scope is narrower than the externref variant: no `const` cases, so qualifier-handling coverage lives mainly in the sibling file.
