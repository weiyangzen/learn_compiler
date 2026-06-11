# Research: sources/llvm-project/clang/test/CodeGen/always-inline.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/always-inline.c`
Purpose: verifies `__always_inline__` causes an inline function body to disappear from emitted IR even when `-fno-inline` is passed. Important symbols/config: `bar`, inline `foo`, `i_want_bar`, and `CHECK-NOT: foo`; integration is frontend honoring of semantic always-inline over global inline disabling. Risks/study notes: this guards language-attribute semantics rather than LLVM optimizer heuristics.
