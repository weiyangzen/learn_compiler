# Research: sources/llvm-project/clang/test/Lexer/has_feature_xray_instrument.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_xray_instrument.cpp`
- Purpose/integration: verifies that `-fxray-instrument` toggles `__has_feature(xray_instrument)` during preprocessing through `%clang_cc1 -E`.
- Risks/study notes: very small surface area, but it locks down feature macro plumbing between driver options and lexer/preprocessor state.
