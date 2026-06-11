# Research: sources/llvm-project/clang/test/SemaCXX/trailing-return-0x.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/trailing-return-0x.cpp`
Purpose: early-C++11 trailing-return-type and deduced-return diagnostics suite. Important symbols: functions `f/g/g2/h/i`, alias tests `T/U`, class template `X` with nested templates, recursion cases `PR12053`, overload conflict `DR1608`, `this->f<0>()` in `PR16273`, and invalid `auto` in alias/function-pointer positions in `PR46637`. Dependencies/integration: C++11 mode with explicit extension diagnostics for C++14 deduced returns; exercises parsing, redeclaration matching, template substitution, and alias equivalence. Risks/study notes: broad syntax/semantic coverage around `auto` return types before full standard support.
