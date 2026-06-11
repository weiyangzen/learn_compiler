# Research: sources/llvm-project/clang/test/CodeGen/target-features-no-error.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-no-error.c`
Purpose: verifies that negative baseline features do not overconstrain unrelated positive requirements. TU codegen disables `sse2`, but `foo` only requires `sse`, so `bar` calling `always_inline foo` is legal. Risk is feature comparison treating “not sse2” as incompatible with “needs sse”.
