# Research: sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias-prev-decl.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias-prev-decl.cpp`
Regression for destructor aliasing when a callsite forces a prior declaration of the complete destructor before the definition appears. The core behavior is that `B::~B` ends with `D1` aliased to `D2`, and `baz()` still calls `D1`; risk is declaration replacement ordering.
