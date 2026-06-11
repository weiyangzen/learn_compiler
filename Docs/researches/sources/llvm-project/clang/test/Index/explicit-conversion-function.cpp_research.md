# Research: sources/llvm-project/clang/test/Index/explicit-conversion-function.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/explicit-conversion-function.cpp`
Purpose: analogous regression for conversion operators under C++20 `explicit(bool)`. Integration: it checks `CXXConversion` cursors are flagged `(explicit)` only for explicit forms, preserving semantic parity with the constructor test.
