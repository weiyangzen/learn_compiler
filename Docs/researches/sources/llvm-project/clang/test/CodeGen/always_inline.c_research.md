# Research: sources/llvm-project/clang/test/CodeGen/always_inline.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/always_inline.c`
Purpose: similar always-inline regression, but using clang driver invocations and `-disable-llvm-passes` to distinguish frontend inlining from later optimization. Important symbols/config: `f0`, `f1`, inline `f2/f3`, and `grep`-based checks that `@f0` is absent normally but present twice without LLVM passes; integration is frontend inliner behavior for `always_inline`. Risks/study notes: useful for separating frontend inlining guarantees from backend/optimizer effects.
