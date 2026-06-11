# Research: sources/llvm-project/clang/test/SemaCXX/static-data-member.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-data-member.cpp`
Purpose: checks storage-class restrictions on out-of-class definitions of static data members. Important symbols: `ABC::a`..`ABC::f` definitions with forbidden `extern`, `static`, `__private_extern__`, `auto`, and pre-C++17 `register`. Dependencies/integration: version-gated only for `register`; otherwise direct parser/Sema rules validated with `-verify -w`. Risks/study notes: the interesting point is not initialization but declaration-specifier legality on member definitions.
