# Research: sources/llvm-project/clang/unittests/Tooling/HeaderIncludesTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/HeaderIncludesTest.cpp`
Purpose: large behavior suite for include insertion/removal. Key symbols: fixture `HeaderIncludesTest`, helpers `insert`/`remove`, mutable `FileName` and `IncludeStyle`, and `IncludeDirective::Import` cases. Deps: `HeaderIncludes`, clang-format include style, replacement helpers/test context, gtest. Role: defines ordering and placement rules across header guards, comments, quoted vs system headers, Google vs LLVM style, `#import`, repeated includes, and C++20 module global-fragment handling. Risks/study notes: text-golden tests are very formatting-sensitive; several `FIXME` comments explicitly mark unsettled behavior, so this file is a good map of current policy boundaries rather than a finalized design.
