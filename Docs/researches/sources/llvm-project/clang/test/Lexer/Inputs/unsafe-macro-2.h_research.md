# Research: sources/llvm-project/clang/test/Lexer/Inputs/unsafe-macro-2.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/unsafe-macro-2.h`
Purpose: usage-site fixture for `restrict_expansion` diagnostics. Important symbols/config: exercises `UNSAFE_MACRO` and `UNSAFE_MACRO_2` in `#if`, `defined`, `ifdef`, `ifndef`, expression context, `#elif`, `#elifdef`, and `#elifndef`, with expected and not-expected warnings. Dependencies/integration: relies on macro metadata set elsewhere; probes both active and skipped conditional branches. Risks/study notes: file documents a known limitation: skipped `#elif*` blocks do not fully diagnose due to `SkipExcludedConditionalBlock`.
