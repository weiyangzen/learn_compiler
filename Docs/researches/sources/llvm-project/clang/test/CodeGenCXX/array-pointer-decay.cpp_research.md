# Research: sources/llvm-project/clang/test/CodeGenCXX/array-pointer-decay.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/array-pointer-decay.cpp`
- Purpose: Smoke test that string literals decay to `const char*` in a simple C++ call context.
- Key points: `g()` just calls `f("hello")`; no `FileCheck` assertions are present. Study note: the file mostly serves as a compile-only regression sentinel.
