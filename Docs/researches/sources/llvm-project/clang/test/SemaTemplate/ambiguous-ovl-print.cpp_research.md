# Research: sources/llvm-project/clang/test/SemaTemplate/ambiguous-ovl-print.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ambiguous-ovl-print.cpp`
Minimal ambiguity diagnostic test. A non-template `f(void*, int)` and template `f(T*, long)` are both viable for `(int*, int)`, so `test_f` must report an ambiguous call and list both candidates. Integration role is stable overload diagnostic printing.
