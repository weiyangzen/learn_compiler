# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld3.c

Source group: `group-005131-149fad2c0d5a`
Grouped report: `Docs/researches/groups/group-005131-149fad2c0d5a_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld3.c`
- Purpose: same pattern as `ld2`, but for 3-register structure loads via `svld3` and `svld3_vnum`, checking lowering to `@llvm.aarch64.sve.ld3.sret.*`.
- Important symbols/configuration: identical macro/test harness pattern as `ld2.c`, including `MODE_ATTR` for SME streaming mode and overloaded-form coverage via `SVE_ACLE_FUNC`.
- Type coverage: integer, floating, `mfloat8`, and `bfloat16` tuple returns of arity 3 such as `svfloat32x3_t` and `svbfloat16x3_t`.
- Lowering details: non-`i8` element types require `convert.from.svbool`; `vnum` variants require a typed `getelementptr` before the `ld3.sret` call; checks assert exact IR tuple size and element type.
- Integration role: protects Clang’s frontend selection of the correct `ld3` intrinsic family and ensures C/C++ ACLE spellings remain ABI-stable across SVE and SME-enabled builds.
- Risks/study notes: this is mostly a matrix test; likely failure modes are wrong predicate narrowing, wrong tuple arity in the intrinsic/result type, or incorrect `vnum` scaling after refactors in builtin lowering.
