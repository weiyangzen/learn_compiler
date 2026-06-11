# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-member-specialization.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-specialization.cpp`
Purpose: positive C++20 regression for explicit specialization of a member function template inside a class template when a generic lambda exists at the same template depth. Key symbols are `FunctionTemplate::S::foo<1>` and the returned lambda; integration is template-depth bookkeeping for specializations.
