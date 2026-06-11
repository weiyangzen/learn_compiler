# Research: sources/llvm-project/clang/test/Lexer/gnu-zero-variadic-macro-argument-fixit.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/gnu-zero-variadic-macro-argument-fixit.c`
Purpose: fix-it quality test for GNU comma-swallowing variadic macros. Important symbols/config: `#define FOO(format, ...) foo(format, ##__VA_ARGS__)` should warn and suggest `__VA_OPT__(,) __VA_ARGS__`. Dependencies/integration: diagnostic engine must emit parseable fix-its in both C23 and C++20. Risks/study notes: this is migration guidance, not just warning presence.
