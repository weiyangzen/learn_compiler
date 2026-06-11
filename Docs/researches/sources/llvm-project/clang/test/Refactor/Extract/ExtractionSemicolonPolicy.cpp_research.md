# Research: sources/llvm-project/clang/test/Refactor/Extract/ExtractionSemicolonPolicy.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/Extract/ExtractionSemicolonPolicy.cpp`
Purpose: verifies extraction preserves or omits semicolons correctly across declarations, `if`, `switch`, loops, `try/catch`, `do/while`, and odd trailing-semi layouts. Important symbols are many named ranges (`adeclstmt`..`nextract`) and the exact rewritten snippets. Integration role: regression suite for refactoring rewrite policy rather than AST selection itself. Risk/study note: semicolon placement is easy to regress because it mixes syntax classification with source-range heuristics.
