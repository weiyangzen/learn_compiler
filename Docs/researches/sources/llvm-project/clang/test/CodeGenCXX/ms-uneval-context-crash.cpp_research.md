# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-uneval-context-crash.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-uneval-context-crash.cpp`
Purpose: smoke test that concepts/requires with lambda expressions in unevaluated context under MS compatibility do not crash. Key symbols are concept `C`, partial specialization `Widget<T>`, `Baz::test`, and `test()`. Dependencies/integration: C++20 concepts plus MS compatibility mode. Risks/study notes: success criterion is simple emission of `?test@@YAXXZ`.
