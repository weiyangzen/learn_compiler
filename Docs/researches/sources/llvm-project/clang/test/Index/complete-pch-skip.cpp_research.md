# Research: sources/llvm-project/clang/test/Index/complete-pch-skip.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-pch-skip.cpp`
Purpose: regression for `CINDEXTEST_COMPLETION_SKIP_PREAMBLE=1` when a PCH-like preamble is supplied with `-include`. Risk/study: it verifies namespace-scope results and macros from the preamble can be skipped while member results from preamble-defined types still work, and also ensures skip-preamble does not break no-preamble local lookup.
