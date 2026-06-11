# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpge.c

Source group: `group-005125-a1aaf3bf596d`
Grouped report: `Docs/researches/groups/group-005125-a1aaf3bf596d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpge.c`
- Purpose: CodeGen regression test for SVE ACLE `svcmpge*` families, checking that Clang lowers greater-than-or-equal comparisons to the expected AArch64 SVE LLVM intrinsics across integer, floating-point, scalar-splat (`_n_`), and wide forms.
- Important symbols/configuration: `MODE_ATTR` adds `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings; `RUN:` lines exercise C and C++, with and without `SVE_OVERLOADED_FORMS`, under `+sve`, plus syntax-only assembly generation under `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>` supplies the ACLE vector/predicate types and builtin declarations; expected IR relies on AArch64 SVE intrinsics such as `llvm.aarch64.sve.cmpge*`, `cmphs*` for unsigned `>=`, `fcmpge*`, and `convert.{from,to}.svbool` for narrower lane widths.
- Integration role: This file validates frontend builtin selection, predicate-width handling, scalar splat lowering via `insertelement`/`shufflevector`, and `wide` lowering (`cmpge.wide` / `cmphs.wide`) where narrow vectors compare against 64-bit lanes.
- Risks and study notes: Unsigned `>=` is not lowered to `cmpge` but to `cmphs`, so signedness bugs would show up here; 8-bit predicates skip `svbool` conversion while 16/32/64-bit lanes require it; scalar and floating variants are especially useful for understanding how ACLE surface APIs map onto a small set of backend intrinsics.
