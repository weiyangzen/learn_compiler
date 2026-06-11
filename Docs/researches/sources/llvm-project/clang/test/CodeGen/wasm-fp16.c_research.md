# Research: sources/llvm-project/clang/test/CodeGen/wasm-fp16.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/wasm-fp16.c`
WebAssembly64 codegen test for native `__fp16` argument/return and memory operations under `-fnative-half-arguments-and-returns`, including pre/post inc/dec and TBAA metadata. Key items are global `g`, functions converting between `i16` and `half`, and the metadata checks; integration role is ABI lowering plus typed memory access correctness, with brittleness from exact TBAA node spelling and unoptimized IR shape.
