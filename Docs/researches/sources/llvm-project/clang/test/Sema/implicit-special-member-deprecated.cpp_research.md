# Research: sources/llvm-project/clang/test/Sema/implicit-special-member-deprecated.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/implicit-special-member-deprecated.cpp`
Purpose: regression for deprecation diagnostics on implicit special members, ensuring implicit/defaulted constructor/copy operations do not warn merely because a member is deprecated. Important symbols/config: `A` with deprecated field `x`, `B` with explicitly defaulted ctor, and calls to default/copy/assign; integration role is C++ special-member diagnostic policy coverage; risk/study note: only direct field use should warn.
