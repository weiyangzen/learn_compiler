# Research: sources/llvm-project/clang/test/PCH/cxx11-inheriting-ctors.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx11-inheriting-ctors.cpp`
Purpose: exercises inheriting constructors through direct includes and chained PCH update records. Important symbols are `Base(int)` and templated `Base(T)`, plus `Test`, `Test2<T>`, and `Test3<B>` using `using Base::Base`/`using B::B`. Dependencies/integration: inheriting-constructor synthesis, template specializations, and debug dumps. Risk/study note: update-record path matters because synthesized constructors may appear after initial AST emission.
