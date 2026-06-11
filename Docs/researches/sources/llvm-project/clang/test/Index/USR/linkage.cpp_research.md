# Research: sources/llvm-project/clang/test/Index/USR/linkage.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/USR/linkage.cpp`
USR regression showing that `extern "C"` linkage specs are omitted from USRs for enclosed declarations and do not themselves produce USRs. Important symbols are namespace `ns` and variable `X`.
