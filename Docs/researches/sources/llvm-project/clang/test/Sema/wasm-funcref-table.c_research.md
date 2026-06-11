# Research: sources/llvm-project/clang/test/Sema/wasm-funcref-table.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/wasm-funcref-table.c`
Tests WebAssembly table declaration restrictions for `__funcref` arrays. Only zero-length static tables are accepted; non-zero length, non-static storage, and subscripting are rejected. This is ABI/toolchain-facing validation of current wasm table modeling.
