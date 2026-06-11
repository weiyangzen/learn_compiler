# Research: sources/llvm-project/clang/test/Lexer/deprecate-macro.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/deprecate-macro.c`
Purpose: full test for `#pragma clang deprecated` on macros, including parse errors and use-site warnings. Important symbols/config: marks `bar`, `foo`, and `frobble`, exercises `#if`, `defined`, `ifdef`, `ifndef`, expression use, `#elif*`, and confirms `#undef`/redefine clears the deprecation state for `frobble`. Dependencies/integration: macro metadata propagation across PP conditionals and directive parsing. Risks/study notes: shares the same skipped-`#elif*` limitation documented in the unsafe-macro tests.
