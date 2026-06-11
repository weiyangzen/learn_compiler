# Research: sources/llvm-project/clang/test/CodeGen/regcall2.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regcall2.c`
Purpose: minimal AVX-512-flavored regcall test for a large vector aggregate return/argument case on x86_64 Win/Linux. Important symbols are `__sVector`, global `A`, and `foo`/`bar`; the test currently only sets up `Win`/`Lin` prefixes with no concrete checks and leaves a `FIXME` about Windows behavior. Dependencies are `<immintrin.h>`, `-target-feature +avx512vl`, and `FileCheck`; integration role is more placeholder/regression scaffold than locked ABI spec. Risk/study notes: because there are no meaningful check lines, this file currently gives weak protection against regressions in large AVX-512 aggregate regcall lowering.
