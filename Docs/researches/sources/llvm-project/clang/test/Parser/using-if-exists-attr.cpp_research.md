# Research: sources/llvm-project/clang/test/Parser/using-if-exists-attr.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/using-if-exists-attr.cpp`
- Purpose: parsing/diagnostics for `using_if_exists` attributes on using-declarations.
- Key details: tests GNU and C++11 attribute spellings before/after individual using declarators, multi-declarator forms, namespace and base-class members, and behavior when the referenced name does not exist.
- Integration/risk/study notes: attribute placement on using-declarations is the core issue; warnings emphasize non-standard placement.
