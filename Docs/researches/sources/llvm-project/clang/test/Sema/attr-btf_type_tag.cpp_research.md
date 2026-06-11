# Research: sources/llvm-project/clang/test/Sema/attr-btf_type_tag.cpp

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-btf_type_tag.cpp`
Purpose: verifies `btf_type_tag` is ignored with a warning in C++ but not in C mode. Important symbols are the `static_assert` in `__cplusplus` and global `ptr`. Dependencies are dual compilation in C++ and `-x c`. Integration role: language-mode gating for a C-oriented attribute. Risk/study note: the test is deliberately small because the semantic point is “ignored in C++.”
