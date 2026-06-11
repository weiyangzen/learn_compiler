# Research: sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/include.cpp

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/include.cpp`
Purpose: include-order fixture that repeats `header1.h` and includes `header2.h`. Integration role: supports inclusion traversal and include-guard-related behavior. Risks/study notes: duplicate include is deliberate, making it useful for checking whether callbacks reflect source inclusion structure.
