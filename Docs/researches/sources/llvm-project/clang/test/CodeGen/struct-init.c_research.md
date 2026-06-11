# Research: sources/llvm-project/clang/test/CodeGen/struct-init.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-init.c`
Purpose: mixed initializer regression test. It covers an offsetof-like pointer subtraction in `ini_entries`, a 1-bit bitfield initializer (`ABHFBF`), a Neon/vector scalar-splat constant in `foo`, and final type emission for a function-pointer-containing struct `fp_struct_foo`. Risk is unusual constant-expression typing and target-specific vector initializer lowering.
