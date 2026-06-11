# Research: sources/llvm-project/clang/test/Analysis/egraph-asm-goto-no-crash.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/egraph-asm-goto-no-crash.cpp`
- Purpose: no-crash test for GNU `asm goto` in the analyzer.
- Important symbols: `testAsmGoto`, `clang_analyzer_warnIfReached`, inline `asm goto` with labels `label1`/`label2`.
- Integration/risk notes: expected-no-diagnostics; comments mark current reachability imprecision, so the value here is parser/CFG/engine robustness rather than correctness.
