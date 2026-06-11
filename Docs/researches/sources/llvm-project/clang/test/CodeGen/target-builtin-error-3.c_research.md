# Research: sources/llvm-project/clang/test/CodeGen/target-builtin-error-3.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error-3.c`
Purpose: mixed negative test for builtin feature requirements and vector ABI warnings. `convert_half(float8)` errors because `__builtin_ia32_vcvtps2ph256` needs `f16c`; later, `avx_test2` warns because passing `float16` without `avx512f` changes the ABI, while `test2` being `always_inline` makes the callsite acceptable. Risk is subtle interaction between inline expansion, builtin gating, and ABI diagnostics.
