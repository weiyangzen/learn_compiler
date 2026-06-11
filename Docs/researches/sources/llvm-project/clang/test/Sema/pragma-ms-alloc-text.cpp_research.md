# Research: sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.cpp`
Broader MSVC `#pragma alloc_text` parsing/semantic coverage in C++. It validates malformed argument lists, requirement for a narrow string literal and C linkage, file-scope restriction, interplay with later `extern "C"` declarations, and acceptance of `static` C-linkage cases. This is a good study file for language-linkage-sensitive pragmas.
