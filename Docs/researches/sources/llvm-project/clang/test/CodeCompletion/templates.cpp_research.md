# Research: sources/llvm-project/clang/test/CodeCompletion/templates.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/templates.cpp`
Purpose: checks completion with class templates, inherited members, and template-partial-specialization constructors. Important symbols are `std::allocator`, `std::vector`, inherited `in_base`, and `X<T*> { X(double); }`; study note is that constructor completion should print `X(<#double#>)` instead of an instantiated template spelling.
