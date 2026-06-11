# Research: sources/llvm-project/clang/test/CodeGen/win-fp128.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/win-fp128.c`
Windows GNU ABI regression for `__float128` return, argument passing, and varargs. Important symbols are `fp128_ret`, `fp128_args`, `fp128_vararg`; integration role is target ABI lowering to `<2 x i64>` and vararg fetch of `fp128`, with study value in contrasting GNU support vs MSVC non-support.
