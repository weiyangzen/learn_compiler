# Research: sources/llvm-project/clang/test/SemaTemplate/pragma-ms_struct.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/pragma-ms_struct.cpp`
Simple layout-related template test under `#pragma ms_struct on` for i686 Apple target. `foo<x>` has `long long` plus `int`, and `sizeof(foo<0>) == 16` is asserted via array bound. Integration role is ABI/layout coverage for pragma effects surviving templating.
