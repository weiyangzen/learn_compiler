# Research: sources/llvm-project/clang/test/SemaCXX/friend-default-parameters.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend-default-parameters.cpp`
Purpose: non-modules variant of the previous friend/default-parameter scenario. Symbols/config: same `Create` / `ObjImpl` pattern, compiled with `-emit-llvm-only`. Dependencies/integration: ensures the core Sema behavior is sound without module serialization involved. Risks/study: useful baseline when comparing failures between module and non-module builds.
