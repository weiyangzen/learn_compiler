# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_st1_vnum.c

Source group: `group-005114-6ce2ed13816e`
Grouped report: `Docs/researches/groups/group-005114-6ce2ed13816e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_st1_vnum.c`
- Purpose: extends `svst1_*` coverage to the `vnum` forms, where both pointer selection and slice numbering depend on a runtime vector-number argument.
- Important symbols/configuration: wrappers accept `int64_t vnum`; all functions are `__arm_streaming __arm_in("za")`; RUN lines mirror the non-`vnum` store tests.
- Dependencies: FileCheck expects `@llvm.vscale.i64()`, byte-address computation via `shl ... 4` and `mul`, `getelementptr i8`, then the same SME `st1*` intrinsics as in `acle_sme_st1.c`.
- Integration role: verifies that Clang implements the ACLE contract for `vnum` by offsetting `ptr` by one scalable vector length times `vnum`, and by folding `vnum` into the emitted slice index.
- Study notes: the IR truncates `i64 vnum` to `i32` for the slice operand, while the pointer offset remains 64-bit; `za128` still uses `st1q` and a `<vscale x 1 x i1>` predicate.
- Risks: the visible tests do not probe overflow or negative-`vnum` behavior; the `i64` to `i32` truncation is intentional in codegen but could hide edge-case ABI questions outside this file.
