# Research: sources/llvm-project/clang/test/SemaTemplate/exception-spec-crash.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/exception-spec-crash.cpp`
Purpose: crash regression for noexcept/defaulted special member interaction when a member has a move constructor with dependent noexcept. Key symbols are `is_nothrow_move_constructible`, `basic_string`, and `Foo`; integration is semantic analysis of defaulted move operations, with risk in exception-spec computation during member-wise generation.
