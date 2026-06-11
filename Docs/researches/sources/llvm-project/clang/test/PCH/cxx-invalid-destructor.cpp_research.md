# Research: sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.cpp`
Purpose: validates Clang can import a PCH built with compiler errors and use it without revalidating, specifically for an invalid destructor declaration. Important symbol is global `Foo f;`. Dependencies/integration: `-fallow-pch-with-compiler-errors` and `-fno-validate-pch`. Risk/study note: this is a robustness path; the AST is knowingly invalid.
