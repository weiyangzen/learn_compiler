# Research: sources/llvm-project/clang/test/Sema/shift-bool.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift-bool.cpp`
C++ `-Wshift-bool` test focused on actual `bool` operands. Left shifts are allowed silently here, while right shifts warn about implicit `bool`-to-`int` conversion; negative counts also warn. Integration role is language-specific shift diagnostics.
