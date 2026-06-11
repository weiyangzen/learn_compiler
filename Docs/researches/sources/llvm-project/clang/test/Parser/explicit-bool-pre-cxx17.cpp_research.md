# Research: sources/llvm-project/clang/test/Parser/explicit-bool-pre-cxx17.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/explicit-bool-pre-cxx17.cpp`
- Purpose: regression for `explicit(bool)` syntax in pre-C++20 modes, ensuring it warns instead of asserting/crashing.
- Key details: constructors `explicit(true)` and `explicit(false)` both produce C++20-extension warnings across C++98–17.
- Integration/risk/study notes: minimal parser robustness case around contextual parsing of `explicit(`.
