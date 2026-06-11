# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-include.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-include.c`
Purpose: broad case-insensitive include-path warning/fix-it coverage for user includes and system includes. Important symbols/config: tests known headers (`<StdDef.h>`), quoted includes, relative paths with `.`/`..`, undiagnosed efficiency exceptions, and one `-isystem` header that intentionally produces no warning. Dependencies/integration: combines filesystem case normalization with include search path classification. Risks/study notes: warning policy differs between user and system search paths.
