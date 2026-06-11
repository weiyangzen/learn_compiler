# Research: sources/llvm-project/clang/test/SemaCXX/generalized-deprecated.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/generalized-deprecated.cpp`
Purpose: verifies generalized `deprecated` attribute spellings in C++11, including standard, GNU, GNU-style, and `__declspec` forms. Symbols/config: `[[deprecated("1")]]`, `[[gnu::deprecated("3")]]`, `__attribute__((deprecated("2")))`, and `__declspec(deprecated("4"))`. Dependencies/integration: warning-policy test that standard `[[deprecated]]` is treated as a C++14 extension in C++11 mode. Risks/study: small but useful for attribute spelling parity.
