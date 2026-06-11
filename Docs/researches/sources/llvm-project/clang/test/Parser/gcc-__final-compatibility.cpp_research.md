# Research: sources/llvm-project/clang/test/Parser/gcc-__final-compatibility.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/gcc-__final-compatibility.cpp`
- Purpose: GNU compatibility diagnostics for `__final` used instead of standard `final`.
- Key details: applies to a class inheritance clause and a virtual member declaration across C++98 and C++11 with `-fgnu-keywords`.
- Integration/risk/study notes: simple extension-warning test.
