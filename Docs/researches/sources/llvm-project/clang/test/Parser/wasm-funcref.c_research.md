# Research: sources/llvm-project/clang/test/Parser/wasm-funcref.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/wasm-funcref.c`
- Purpose: parse-time target gating for WebAssembly `__funcref`.
- Key details: on a PowerPC triple, typedefs using `__funcref` must error immediately as invalid outside WebAssembly.
- Integration/risk/study notes: target-specific keyword rejection.
