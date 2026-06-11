# Research: sources/llvm-project/clang/test/SemaCXX/using-hiding.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-hiding.cpp`
- Purpose: focuses on how using-directives interact with declarations that hide or do not hide each other across namespaces.
- Important symbols/config: namespaces `A` and `B` each define `X` differently; `Test1a`..`Test7d` vary declaration order, using order, and whether `X` is a class or function.
- Dependencies/integration: lookup merging, hiding rules between tags/functions, and the effect of local declarations inside imported namespaces.
- Risks/study notes: this is a semantic corner-case matrix. It is useful when changing name-lookup conflict rules because similar-looking setups intentionally produce different ambiguity outcomes.
