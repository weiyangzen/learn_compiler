# Research: sources/llvm-project/clang/test/Lexer/bitint-constants-compat.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/bitint-constants-compat.c`
Purpose: compatibility diagnostics test for C23 `_BitInt` literal suffixes in C17, C2x compatibility mode, and C++. Important symbols/config: `uwb` and `wb` suffixes are accepted as extensions/incompatibilities in C, but invalid in C++; `__uwb` / `__wb` flip the behavior. Dependencies/integration: couples lexer suffix parsing to language-mode-specific diagnostics. Risks/study notes: the distinction between C spellings and C++ underscored spellings is central.
