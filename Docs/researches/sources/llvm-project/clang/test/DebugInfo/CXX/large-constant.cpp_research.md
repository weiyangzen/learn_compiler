# Research: sources/llvm-project/clang/test/DebugInfo/CXX/large-constant.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/large-constant.cpp`
Purpose: no-crash regression for debug info with large `__uint128_t` constants. Key symbols are typedef `word128`, `m126`, and `foo()`. Integration is wide-constant handling in DI/codegen.
