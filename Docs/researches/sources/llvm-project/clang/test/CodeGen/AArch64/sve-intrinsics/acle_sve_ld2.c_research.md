# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld2.c

Source group: `group-005131-149fad2c0d5a`
Grouped report: `Docs/researches/groups/group-005131-149fad2c0d5a_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld2.c`
- Purpose: codegen regression test for SVE ACLE `svld2` and `svld2_vnum` tuple loads, verifying Clang lowers 2-register structure loads to `@llvm.aarch64.sve.ld2.sret.*` intrinsics.
- Important symbols/configuration: `SVE_ACLE_FUNC` switches between overloaded and fully spelled ACLE names; `MODE_ATTR` becomes `__arm_streaming` under SME; `RUN` lines exercise C/C++, overloaded/non-overloaded forms, and compile-only ABI checks with `-fclang-abi-compat=latest`.
- Type coverage: signed/unsigned integer, `float16/32/64`, `mfloat8`, and `bfloat16`; each function checks the exact tuple return shape such as `svint32x2_t -> { <vscale x 4 x i32>, <vscale x 4 x i32> }`.
- Lowering details: byte-width variants use the predicate directly; wider element widths first narrow `svbool_t` with `@llvm.aarch64.sve.convert.from.svbool.*`; `vnum` variants must materialize address stepping with `getelementptr` on the scalable vector element type before the load intrinsic.
- Integration role: this file pins the ACLE-to-LLVM IR contract for tuple load builtins and SME streaming compatibility, so backend/frontend changes that alter intrinsic names, predicate widths, or address scaling should trip here.
- Risks/study notes: the test is intentionally repetitive and brittle to IR spelling changes; the main correctness points are predicate-width conversion, exact tuple arity, and `vnum` address computation by element type rather than raw byte arithmetic.
