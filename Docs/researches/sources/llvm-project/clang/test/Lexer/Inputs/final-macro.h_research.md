# Research: sources/llvm-project/clang/test/Lexer/Inputs/final-macro.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/final-macro.h`
Purpose: helper header for macro deprecation / unsafe-header diagnostics. Important symbols/config: `#if Foo` annotated with expected warnings for both deprecated and restricted-expansion states. Dependencies/integration: imported by tests that pre-mark `Foo`. Risks/study notes: validates that simple conditional use triggers multiple macro policy diagnostics.
