# Research: sources/llvm-project/clang/test/SemaCXX/invalid-template-params.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-params.cpp`
Purpose: parser recovery for malformed template parameter lists that accidentally introduce incomplete non-type parameters or broken nested declarations. Symbols/config: template class `Foo`, bogus `UBar`, class `C0`, malformed `S0`, and constructor/member uses of `S0<int>`. Dependencies/integration: ensures later uses still diagnose coherently after early template-parameter parse failures. Risks/study: the comments/notes are important here because the parser is forced into a recovery path that can easily cascade.
