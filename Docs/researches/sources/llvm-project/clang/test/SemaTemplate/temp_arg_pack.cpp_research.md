# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_pack.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_pack.cpp`
Tests deduction involving template argument packs in type and NTTP positions. `deduce_pack_non_pack::g` checks mismatch between fixed and variadic template arguments, while `pr39231` tests shared NTTP packs across operands and arithmetic combination into a new `integer_sequence`. Integration role is pack deduction diagnostics and NTTP pack expansion semantics.
