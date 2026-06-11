# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-x86-sse2-builtins.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-sse2-builtins.cpp`
Purpose: baseline constexpr coverage for SSE2 conversions and vector min/max with `+sse2`. Important symbols are `_mm_cvtsd_ss`, `_mm_cvtpd_ps`, `_mm_min/max_ps`, `_mm_min/max_pd`, plus NaN/Inf/subnormal/inexact inputs and helper matchers from `emmintrin.h`/`builtin_test_helpers.h`. Integration role is the non-AVX masked baseline for strict floating-point constant evaluation; compare it with the AVX-512 files to isolate extension-specific behavior from generic evaluator policy.
