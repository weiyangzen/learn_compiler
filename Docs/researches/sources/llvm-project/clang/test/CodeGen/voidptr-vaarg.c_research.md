# Research: sources/llvm-project/clang/test/CodeGen/voidptr-vaarg.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/voidptr-vaarg.c`
WebAssembly-focused IR regression for `emitVoidPtrVAArg` lowering, using `__builtin_va_arg` over scalars, small/large aggregates, empty structs, vectors, bitfields, and alignment-changing sequences. Key symbols are the helper structs/types (`one_int_t`, `two_double_t`, `v128_t`, `BF`) and the `wasm32-unknown-unknown` RUN line; integration role is validating direct vs indirect vararg fetch, slot post-increment, and `llvm.ptrmask` alignment fixups, with brittleness risk from exact IR shape and target ABI assumptions.
