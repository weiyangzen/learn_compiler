# Research: sources/llvm-project/clang/test/CoverageMapping/strong_order.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/strong_order.cpp`
Purpose: crash regression for C++23 `<=>` with mocked `std::strong_ordering` and deleted `operator==`. Key symbols are `strong_ordering`, `MyStruct`, and `foo`; dependency is `-std=c++23`. Risk/study: this guards coverage mapping over synthesized comparison operators and unspecified-parameter overload patterns, not emitted mapping text.
