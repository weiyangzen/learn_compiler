# Research: sources/llvm-project/clang/test/Lexer/Inputs/tokens-between-ifndef-and-define.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/tokens-between-ifndef-and-define.h`
Purpose: negative guard fixture with intervening tokens. Important symbols/config: after `#ifndef tokens_between`, it inserts `const int pi = 3;` before `#define pi_is_bad`. Dependencies/integration: used by header-guard heuristics. Risks/study notes: proves Clang should reject guards when ordinary tokens appear between the guard open and define.
