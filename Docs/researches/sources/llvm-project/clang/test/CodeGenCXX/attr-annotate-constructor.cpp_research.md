# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-constructor.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-constructor.cpp`
- Purpose: Crash regression for `[[clang::annotate]]` applied to a constructor.
- Key points: `Foo` has an annotated default constructor and a global instance `foo`; the file only needs to compile to LLVM IR. Study note: no behavior beyond “does not crash” is asserted.
