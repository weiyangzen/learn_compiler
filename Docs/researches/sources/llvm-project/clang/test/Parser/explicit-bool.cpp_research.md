# Research: sources/llvm-project/clang/test/Parser/explicit-bool.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/explicit-bool.cpp`
- Purpose: disambiguation test for `explicit(bool)` versus older grammar interpretations across C++17 and C++20.
- Key details: `disambig::A` contains forms that looked like constructors or conversion operators pre-C++20; `B` contains cases that should be treated as `explicit(bool)` extensions earlier. Diagnostics distinguish “will be parsed as explicit(bool)” from real C++20 parsing errors and compatibility warnings.
- Integration/risk/study notes: high-value grammar study for token-sequence reinterpretation between standards.
