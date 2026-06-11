# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld4.c

Source group: `group-005131-149fad2c0d5a`
Grouped report: `Docs/researches/groups/group-005131-149fad2c0d5a_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld4.c`
- Purpose: verifies 4-register structure load builtins `svld4` and `svld4_vnum` lower to `@llvm.aarch64.sve.ld4.sret.*`.
- Important symbols/configuration: same `SVE_ACLE_FUNC` dual spelling support and SME-sensitive `MODE_ATTR`; `RUN` lines again cover C/C++, overloaded forms, and ABI compile checks.
- Type coverage: integer, FP, `mfloat8`, and `bfloat16` tuple types with arity 4 such as `svuint64x4_t` and `svfloat16x4_t`.
- Lowering details: exact checks enforce predicate narrowing for wider lanes, typed `getelementptr` for `vnum`, and the 4-value aggregate return from `ld4.sret`.
- Integration role: extends the tuple-load coverage across structure arities 2/3/4, so the repository has parallel tests for the family of SVE multi-vector loads rather than only a single representative case.
- Risks/study notes: very high duplication means updates can drift between arities; the interesting semantic points are still predicate conversion and typed scalable-vector addressing, not the wrapper C functions themselves.
