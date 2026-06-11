# Research: sources/llvm-project/clang/test/Lexer/Inputs/inc2.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/inc2.h`
Purpose: companion stress fixture containing a very large block comment. Important symbols/config: one giant comment body inflates per-include source-location usage. Dependencies/integration: repeatedly included through `inc1.h` to trigger “translation unit is too large” diagnostics. Risks/study notes: comment size is the mechanism; altering length weakens the overflow trigger.
