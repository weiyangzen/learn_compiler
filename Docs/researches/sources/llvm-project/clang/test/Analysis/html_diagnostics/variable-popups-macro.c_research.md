# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/variable-popups-macro.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/variable-popups-macro.c`
- Purpose: tests popup suppression inside macro spellings in HTML reports.
- Important symbols: macro `MACRO`, `foo2`, local `b`.
- Integration/risk notes: current UI deliberately avoids variable popups inside macros; the test locks that behavior in.
