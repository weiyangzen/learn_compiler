# Research: sources/llvm-project/clang/test/CodeGenCXX/optnone-and-attributes.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-and-attributes.cpp`
Purpose: ensures `optnone` dominates conflicting optimization-related attributes and remains compatible with others. Important symbols: `func1`-`func5`, `noreturn_function`, imported/exported DLL functions; checks verify shared attribute sets containing `noinline`+`optnone`, preservation of `noreturn`, and absence of `optnone` on `dllimport` decls. Dependencies/integration: MinGW/MS extensions mode. Risks/study notes: this catches invalid IR combinations like `always_inline` plus `noinline`.
