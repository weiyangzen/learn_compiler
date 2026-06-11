# Research: sources/llvm-project/clang/test/Lexer/cxx1z-trigraphs.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx1z-trigraphs.cpp`
Purpose: C++17 trigraph enable/disable behavior test. Important symbols/config: `??=` should become `#` when enabled, `??/` line-splicing cases produce different warnings/errors depending on `ENABLED_TRIGRAPHS`, with z/OS special-cased. Dependencies/integration: exercises front-end flags `-ftrigraphs` / `-fno-trigraphs`. Risks/study notes: both token conversion and diagnostic text are mode-sensitive.
