# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-signbit.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-signbit.c`
This is a focused builtin lowering test for `__builtin_signbitl` on PPC `long double`. `test` takes `ppc_fp128`, and the checks show Clang extracting the high sign information by truncating to `i64`, comparing against zero, and zero-extending to `i32`. It guards frontend/codegen knowledge of PPC long-double layout, not library behavior.
