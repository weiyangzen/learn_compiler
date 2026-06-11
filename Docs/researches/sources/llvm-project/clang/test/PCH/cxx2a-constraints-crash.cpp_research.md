# Research: sources/llvm-project/clang/test/PCH/cxx2a-constraints-crash.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx2a-constraints-crash.cpp`
Purpose: robustness regression for constrained constructors and deduction guides, plus a malformed concept declaration after the header guard. Important symbols are concept `not_same_as`, template `subrange<Kind>` with two constrained ctors, deduction guide `subrange(R) -> subrange<42>`, and `GH99036::concept C;` expected error. Dependencies/integration: constraints parsing, guide selection, and PCH on erroneous source. Risk/study note: crash prevention under partial recovery is the main goal.
