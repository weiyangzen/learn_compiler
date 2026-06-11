# Research: sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/hello.cpp

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/hello.cpp`
Purpose: minimal parseable C++ file calling `printf`. Integration role: basic `Index.parse` success fixture. Risks/study notes: depends on system header resolution for `stdio.h`, so it is closer to a real parse than pure unsaved-buffer tests.
