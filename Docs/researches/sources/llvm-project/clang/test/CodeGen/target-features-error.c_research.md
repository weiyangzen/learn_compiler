# Research: sources/llvm-project/clang/test/CodeGen/target-features-error.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-error.c`
Purpose: base case for inlining across feature boundaries. `foo` is `always_inline,target("avx")`; `bar` is plain and must receive an error because inlining would require AVX in the caller. Risk is always_inline overriding subtarget legality.
