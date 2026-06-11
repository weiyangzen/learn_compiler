# Research: sources/llvm-project/clang/test/SemaCXX/unused-functions.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unused-functions.cpp`
- Purpose: ensures `-Wunused` does not spuriously diagnose unused static/template functions in this scenario.
- Important symbols/config: `static int foo`, template `get_from_foo`, ordinary `g`, and a deleted anonymous-namespace function.
- Dependencies/integration: unused-function analysis, template instantiation use accounting, and deleted-function exemption.
- Risks/study notes: this is mostly a “no diagnostics” guard.
