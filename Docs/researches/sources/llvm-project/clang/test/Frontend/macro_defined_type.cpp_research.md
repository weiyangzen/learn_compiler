# Research: sources/llvm-project/clang/test/Frontend/macro_defined_type.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/macro_defined_type.cpp`
Purpose: semantic test for attributes applied through macro-expanded type spellings. Important coverage is `noderef`, `_LIBCPP_FLOAT_ABI`/`pcs("aapcs")`, and macro-wrapped calling-convention attributes; study note is that it checks attribute placement/diagnostics survive macro expansion.
