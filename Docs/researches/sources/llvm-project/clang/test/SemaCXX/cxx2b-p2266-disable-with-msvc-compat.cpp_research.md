# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-p2266-disable-with-msvc-compat.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-p2266-disable-with-msvc-compat.cpp`
- Purpose: regression test for temporarily disabling simpler implicit move behavior in STL/system-header contexts under `-fms-compatibility`.
- Important symbols: repeated `mt*`, `ut*`, `st*` functions returning by reference/value from named parameters to distinguish old vs new implicit-move behavior; `nocopy`.
- Dependencies/configuration: three top-level modes plus self-inclusion via `#include __FILE__`, `SYSTEM`, and `#pragma GCC system_header`.
- Integration role: validates Clang’s policy split between user code, namespace `std`, and system-header code under MSVC compatibility.
- Risks/study notes: highly configuration-sensitive; note the typo check uses `__cpluscplus`, but only as in-file expected behavior, not a reusable pattern.
