# Research: sources/llvm-project/clang/test/Lexer/Inputs/different-define.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/different-define.h`
Purpose: malformed header-guard fixture where the `#define` names a different macro. Important symbols/config: `#ifndef different_define` then `#define FOO 5`. Dependencies/integration: used by guard-detection tests. Risks/study notes: distinguishes “first directive pattern” from a true self-guard.
