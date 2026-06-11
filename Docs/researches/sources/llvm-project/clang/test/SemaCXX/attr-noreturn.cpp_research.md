# Research: sources/llvm-project/clang/test/SemaCXX/attr-noreturn.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-noreturn.cpp`
Purpose: broad `noreturn` dataflow/overload test suite covering reachability, destructors that never return, function-pointer conversions, templates, overload resolution, and stripping-but-not-introducing `noreturn` on function pointers. Integration role is heavy: it exercises semantic merging plus control-flow analysis, and the file documents known flow-analysis limits for deletes and virtual destructors.
