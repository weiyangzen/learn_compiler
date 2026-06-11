# Research: sources/llvm-project/clang/test/Interpreter/virtualdef-outside.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/virtualdef-outside.cpp`
Purpose: regression test for duplicate vtable symbol generation when virtual methods are defined outside the class in separate incremental chunks. Important symbols: `X1::vi`, `X2::vo`, `X3` with mixed inline/out-of-line nonvirtual and virtual methods plus destructor. Integration: validates vtable/key-function handling in incremental codegen. Risks/study: tied directly to a past duplicate-symbol bug.
