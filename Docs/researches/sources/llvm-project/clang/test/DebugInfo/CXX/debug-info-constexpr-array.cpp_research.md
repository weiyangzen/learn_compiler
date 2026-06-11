# Research: sources/llvm-project/clang/test/DebugInfo/CXX/debug-info-constexpr-array.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/debug-info-constexpr-array.cpp`
Purpose: verifies `extraData` emission on debug members for constexpr static arrays of supported integer-like element types, and its absence for unsupported 128-bit/floating arrays. Key symbols are `Test::STR/NUMS/SHORTS/INTS/LONGS/NEG/I128/U128/FLOATS/DOUBLES`. Integration is richer constant-value attachment to DI member declarations.
