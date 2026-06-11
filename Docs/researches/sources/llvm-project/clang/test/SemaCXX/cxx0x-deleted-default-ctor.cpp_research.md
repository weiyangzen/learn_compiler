# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-deleted-default-ctor.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-deleted-default-ctor.cpp`
Purpose: exercises implicit deletion of default constructors for unions, anonymous unions, const members, deleted base/member special members, ambiguous defaults, and access control. Important symbols: `bad_union*`, `bad_const`, `defaulted_delete`, `late_delete`, and the `empty` namespace warning cases. Dependencies are special-member synthesis, union rules, access checking, and anonymous union initialization constraints. Integration role: ensures Clang reports *why* the implicit default constructor is deleted via attached notes on the offending member/base. Risk/study note: the `good_union` comment shows at least one area where behavior is accepted pragmatically despite implementation limitations.
