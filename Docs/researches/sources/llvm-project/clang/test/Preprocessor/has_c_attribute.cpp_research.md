# Research: sources/llvm-project/clang/test/Preprocessor/has_c_attribute.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/has_c_attribute.cpp`
Purpose: confirms `__has_c_attribute` is not available in C++ mode. Important symbols/configuration: expected undefined function-like macro errors. Dependencies: language-mode gating of builtin query macros. Integration role: prevents accidental cross-language exposure. Risks: low. Study notes: short negative coverage.
