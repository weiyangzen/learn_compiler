# Research: sources/llvm-project/clang/test/SemaTemplate/nss-recovery.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nss-recovery.cpp`
Recovery test for nested-name-specifier handling after an undeclared identifier inside `decltype(undef())::Type`. Purpose is to avoid cascaded bogus “missing typename” style errors; integration role is diagnostic recovery quality.
