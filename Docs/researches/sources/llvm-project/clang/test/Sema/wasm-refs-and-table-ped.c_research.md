# Research: sources/llvm-project/clang/test/Sema/wasm-refs-and-table-ped.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/wasm-refs-and-table-ped.c`
Pedantic-mode smoke test that a zero-length static `__externref_t` table is accepted on wasm reference-types targets. Its role is to ensure pedantic mode does not reject the supported wasm extension. Very small compatibility regression.
