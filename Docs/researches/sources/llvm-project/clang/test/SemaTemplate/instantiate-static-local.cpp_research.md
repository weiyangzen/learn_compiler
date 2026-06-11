# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-static-local.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-static-local.cpp`
Purpose: regression for static locals used as references in deduced return types through `decltype`, ensuring no crash on lifetime/instantiation edge cases. Key symbols are `A<int &>`, `S()`, and disabled `T()` case; integration is static-local ownership with template instantiation.
