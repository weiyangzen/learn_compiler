# Research: sources/llvm-project/clang/test/SemaCXX/deprecated.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated.cpp`
Purpose: large language-versioned deprecation suite covering dynamic exception specs, `register`, bool increment, string-literal-to-`char*`, access declarations, deprecated copy operations, comma in subscripts, volatile deprecations, enum arithmetic, array comparison, and attribute-based `[[deprecated]]`. Important config is a dense C++98/C++11/C++14/C++17/C++20 matrix with optional `NO_DEPRECATED_FLAGS`; symbols cluster in `DeprecatedCopy`, `DeprecatedVolatile`, `ArithConv`, `ArrayComp`, and `GH90073`. Integration role: central warning-policy test for SemaCXX; risk is very high for wording, standard-version gating, and warning-group interactions.
