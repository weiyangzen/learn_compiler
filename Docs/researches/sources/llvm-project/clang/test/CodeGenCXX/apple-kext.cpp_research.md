# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext.cpp`
- Purpose: Baseline Apple kext global constructor/destructor and destructor-attribute behavior test.
- Key points: global `test0::a` produces explicit `llvm.global_ctors/dtors` wrappers; `testBaseDestructor::D` checks that the base destructor `D2` is marked `alwaysinline` while `D1/D0` remain non-inlined. Risks/study notes: the key integration point is kext-specific global lifetime handling without `__cxa_atexit`.
