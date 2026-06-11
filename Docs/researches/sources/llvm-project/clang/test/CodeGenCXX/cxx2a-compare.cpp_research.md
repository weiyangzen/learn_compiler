# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-compare.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-compare.cpp`
Purpose: tests lowering of `<=>` for signed, unsigned, floating, pointer, constant, and enum operands using libc++ comparison category types. Important symbols are `test_signed`, `test_unsigned`, `float_test`, `ptr_test`, `test_constant`, and `unscoped_enum_test`; checks inspect the exact compare/select/store sequences into `strong_ordering` or `partial_ordering`. Risk: very ABI- and constant-folding-sensitive, especially around category object layout and enum promotion.
