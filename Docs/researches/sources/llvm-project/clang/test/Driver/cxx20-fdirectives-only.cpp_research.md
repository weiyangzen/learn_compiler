# Research: sources/llvm-project/clang/test/Driver/cxx20-fdirectives-only.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/cxx20-fdirectives-only.cpp`
- Purpose: tests `-fdirectives-only` in normal preprocessing and automatic header-unit preprocessing.
- Important config: `-std=c++20 -E`, manual `-fdirectives-only`, and implicit addition under `-fmodule-header=user`.
- Integration role: C++20 header-unit preprocessing pipeline test.
- Risks/study notes: key behavior is that header-unit preprocessor jobs implicitly adopt directives-only mode.
