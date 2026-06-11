# Research: sources/llvm-project/clang/test/Lexer/Inputs/bad-header-guard.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/bad-header-guard.h`
Purpose: another malformed guard fixture. Important symbols/config: `#ifndef bad_header_guard` followed by `#define bad_guard`, so guard macro names mismatch. Dependencies/integration: used by header-guard recognition tests. Risks/study notes: checks that detection requires macro identity, not just `ifndef`/`define` shape.
