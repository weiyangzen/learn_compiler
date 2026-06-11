# Research: sources/llvm-project/clang/test/ExtractAPI/function_noexcepts.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/function_noexcepts.cpp`
Verifies that free-function `noexcept`, `noexcept(true)`, and `noexcept(false)` spellings are preserved in declaration fragments. Important symbols are `getFoo`, `getBar`, and `getFooBar`, each still typed as ordinary `c++.func` entries with unchanged precise IDs. Risk: the test checks rendering, not semantic lowering of exception specifications.
