# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-function-params.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-function-params.cpp`
Purpose: tests function-type template parameters, pointer-to-function NTTPs, weird parameter-type instantiation, and Boost-like concept-check machinery. Key symbols are the `if_` / `requirement_` network, `instF0`, `FuncPtr`, `PR6990`, and `InstantiateFunctionTypedef::X`; integration is parameter-type substitution and target calling-convention attributes.
