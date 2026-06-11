# Research: sources/llvm-project/clang/test/SemaCXX/function-extern-c.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/function-extern-c.cpp`
Purpose: warns on `extern "C"` functions whose signatures use user-defined or incomplete return types incompatible with C, while allowing safe parameter/return cases. Symbols/config: types `A`, `S`, `U`, `S2`, `mypodstruct`, namespaces `test2`, `test3`, `rdar13364028`, and pragma-based warning suppression. Dependencies/integration: semantic warning coverage for C-linkage compatibility rules and redeclaration behavior. Risks/study: the file distinguishes return-type warnings from parameter acceptance; note the one-time warning behavior on first declaration of incomplete types.
