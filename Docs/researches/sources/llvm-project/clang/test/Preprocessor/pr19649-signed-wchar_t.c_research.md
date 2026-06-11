# Research: sources/llvm-project/clang/test/Preprocessor/pr19649-signed-wchar_t.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pr19649-signed-wchar_t.c`
Purpose: regression for preprocessor constant-expression evaluation with signed `wchar_t`. Important condition is `#if (L'\0' - 1 > 0)` on targets/options where `wchar_t` should behave signed. Integration role: ensures no erroneous `#error` fires for the selected triples/flags. Study note: target and `-fno-signed-char` are red herrings here; the test is about wide-character signedness.
