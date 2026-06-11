# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-subscript.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-subscript.cpp`
Purpose: tests subscript operator resolution in templates, including overloaded `operator[]`, implicit conversions for indices, and a simple boolean-result regression. Key symbols are `Sub0`, `Sub1`, `ConvertibleToInt`, `Subscript0`, and `S<int>::operator[]`; integration is overload resolution for `[]`, including C++23 mode coverage.
