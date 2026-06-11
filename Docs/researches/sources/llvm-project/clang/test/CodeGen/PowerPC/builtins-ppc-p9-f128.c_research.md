# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p9-f128.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p9-f128.c`
- Purpose: verifies Power9 `__float128` builtins that round to odd and VSX scalar exponent helpers lower to dedicated LLVM PPC intrinsics.
- Configuration: requires `powerpc64le-unknown-linux-gnu`, `-target-cpu pwr9`, and `+float128`.
- Important symbols: global `__float128` values `A/B/C`; test functions for odd-rounding sqrt/FMA/add/sub/mul/div/trunc, exponent insert/extract, and `__builtin_ppc_test_data_class`.
- Dependencies: frontend support for `__float128`, Power9 target features, and LLVM intrinsics such as `@llvm.ppc.sqrtf128.round.to.odd`, `@llvm.ppc.scalar.insert.exp.qp`, and `@llvm.ppc.test.data.class.f128`.
- Integration role: this is a narrow ABI/codegen contract test for Clang builtin spelling to intrinsic mapping, not runtime semantics.
- Risks: checks are intentionally thin and mostly assert the callee name plus return type; they would not catch subtler operand-order or fast-math regressions.
- Study notes: `insert_exp_qp` mixes a floating operand with an integer exponent field; `test_data_class_f128` is the only function using an explicit `CHECK-LABEL`, suggesting special interest in its exact call form.
