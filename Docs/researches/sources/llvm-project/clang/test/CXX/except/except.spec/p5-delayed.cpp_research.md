# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p5-delayed.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-delayed.cpp`
- Regression for delayed parsing / checking of exception specifications in nested class relationships. Most structs are accepted delayed-resolution cases; `F` is the negative case where an override becomes more lax.
- The important pattern is nested `X` / `Y` where `Y` appears inside the base’s `throw(Y)` before its full definition. Integration is override checking with incomplete-yet-soon-complete types.
