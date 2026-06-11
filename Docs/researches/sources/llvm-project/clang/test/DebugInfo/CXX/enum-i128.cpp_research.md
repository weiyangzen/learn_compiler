# Research: sources/llvm-project/clang/test/DebugInfo/CXX/enum-i128.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum-i128.cpp`
Purpose: checks debug info for enum class values backed by 128-bit integer types, including signedness. Key symbols are `enum class uns : __uint128_t` and `sig : __int128`. Integration is wide-integer constant serialization into `DIEnumerator`.
