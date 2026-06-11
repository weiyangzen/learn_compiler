# Research: sources/llvm-project/clang/test/CodeGen/block-with-perdefinedexpr.cpp

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/block-with-perdefinedexpr.cpp`
Purpose: verifies `__FUNCTION__`, `__PRETTY_FUNCTION__`, and `__func__` expansion inside C++ blocks, including methods, constructors/destructors, namespaces, and lambdas containing blocks. Key symbols are the generated private string constants whose names encode each block invoke function. Integration role: protects name-generation logic for predefined expressions when nested inside block synthesis and C++ mangling contexts. Risk/study note: the expected strings differ subtly between free functions, methods, and lambda call operators, so this file is a good map of those conventions.
