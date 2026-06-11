# Research: sources/llvm-project/clang/test/SemaCXX/for-static-assert.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/for-static-assert.cpp`
Purpose: confirms C++ rejects `static_assert` in the initializer slot of a `for` loop even though C permits it. Symbols/config: one function `f` containing `for(static_assert(true);;)`. Dependencies/integration: a minimal syntax/semantic regression test. Risks/study: valuable as a language-difference guard between C and C++ parsers.
