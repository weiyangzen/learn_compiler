# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_minv.c

Source group: `group-005135-3075e18045ea`
Grouped report: `Docs/researches/groups/group-005135-3075e18045ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_minv.c`
- Purpose: codegen test for SVE ACLE `svminv*` reduction intrinsics, covering signed integer, unsigned integer, and floating-point minimum-reduction forms.
- Important symbols/configuration: `MODE_ATTR` switches to `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded ACLE spellings; `RUN` lines exercise C/C++, overloaded forms, LLVM IR emission, and plain assembly acceptance for both `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>` types (`svbool_t`, `svint*_t`, `svuint*_t`, `svfloat*_t`), LLVM AArch64 SVE intrinsics such as `llvm.aarch64.sve.sminv/uminv/fminv`, plus `convert.from.svbool` when element widths narrow the predicate.
- Integration role: validates Clang builtin selection and ABI/mangling for reduction intrinsics, and checks that predicate-width conversion happens for 16/32/64-bit element variants before lowering to the correct backend intrinsic.
- Risks and study notes: signedness and FP/int opcode selection are easy places for regressions; note that 8-bit forms use the full `svbool_t` mask directly while larger element widths require explicit predicate conversion. The test is intentionally narrow: it proves lowering shape, not runtime math edge cases.
