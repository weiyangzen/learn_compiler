# Research: sources/llvm-project/clang/unittests/Tooling/HeaderAnalysisTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/HeaderAnalysisTest.cpp`
Purpose: validates header self-containment heuristics, `#import` detection, and IWYU pragma parsing. Key symbols: `isSelfContainedHeader`, `codeContainsImports`, `parseIWYUPragma`, and `TestInputs` with extra in-memory headers. Deps: `HeaderAnalysis.h`, preprocessor/header-search state, `TestAST`, gtest/gmock. Role: specifies what header forms count as self-contained and what comment syntax qualifies as an IWYU pragma. Risks/study notes: coverage is heuristic and small-sample; `bad.h`/`unguarded.h` represent only a couple of failure modes, so behavior outside these patterns is not demonstrated here.
