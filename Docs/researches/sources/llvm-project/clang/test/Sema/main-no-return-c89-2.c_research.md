# Research: sources/llvm-project/clang/test/Sema/main-no-return-c89-2.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/main-no-return-c89-2.c`
- Purpose: checks that `int main()` ending only through `exit(1)` does not trigger `-Wmain-return-type`.
- Key symbols: hand-declared `void exit(int);`, constant `if (1)` path, `expected-no-diagnostics`.
- Integration/risk/study: exercises noreturn-like control-flow reasoning without including headers; if Clang’s path analysis for guaranteed exit changes, this test will move.
