# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/counter.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/counter.c`
- Purpose: regression for `__COUNTER__` stability in HTML re-lexing.
- Important symbols: `foo`, `bar`, `__COUNTER__`.
- Integration/risk notes: confirms re-lexing does not monotonically keep advancing counters across separate reports, even though the current values are still offset from the ideal.
