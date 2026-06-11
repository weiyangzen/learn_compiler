# Research: sources/llvm-project/clang/test/SemaCXX/vararg-default-arg.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vararg-default-arg.cpp`
- Purpose: simple regression ensuring a defaulted fixed parameter before `...` works with an empty call.
- Important symbols/config: `void f2(const char * = __null, ...);` then `f2();`.
- Dependencies/integration: default arguments plus variadic function declaration/call semantics.
- Risks/study notes: tiny parser/Sema acceptance case.
