# Research: sources/llvm-project/clang/test/Lexer/Inputs/bad-header-guard-defined.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/bad-header-guard-defined.h`
Purpose: negative fixture for header-guard detection heuristics. Important symbols/config: starts with `#if !defined(foo)` but defines `goo`, not `foo`, then contains `int n;`. Dependencies/integration: consumed by tests that classify probable header guards. Risks/study notes: intentionally near-miss structure verifies Clang does not accept arbitrary `defined()` wrappers as a valid guard.
