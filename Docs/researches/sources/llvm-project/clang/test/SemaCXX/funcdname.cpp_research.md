# Research: sources/llvm-project/clang/test/SemaCXX/funcdname.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/funcdname.cpp`
Purpose: validates MSVC-compatible `__FUNCDNAME__` contents and sizes in ordinary functions, templates, constructors, destructors, and `main`. Symbols/config: Windows triple, `-fms-compatibility`, `static_assert(sizeof(__FUNCDNAME__) == ...)`, and sample decorated-name comments. Dependencies/integration: this is an ABI/extension test for function-name string builtins. Risks/study: the assertions only check length, but the literal comments document the intended decorated names.
