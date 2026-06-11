# Research: sources/llvm-project/clang/test/SemaCXX/string-plus-char.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/string-plus-char.cpp`
Purpose: tests Clang’s warning that `pointer + character` on string pointers is numeric pointer arithmetic, not string concatenation. Important symbols: class `A` with constructors/operator+, and expressions like `s + 'a'`, `str + 'c'`, `wstr + L'c'`, `str + u'a'`. Dependencies/integration: warning-only semantic check; relies on distinguishing literal character operands from ordinary `char` variables, so `str + c` does not warn. Risks/study notes: a diagnostic-heuristic test, not language legality; changes in warning suppression heuristics would affect it.
