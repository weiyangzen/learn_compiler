# Research: sources/llvm-project/clang/test/Lexer/counter.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/counter.c`
Purpose: simple `__COUNTER__` monotonicity test including token pasting. Important symbols/config: `UNIQUE(x)` pastes `x` with `__COUNTER__`, and `FileCheck` expects `0, foo1, foo2, 3`. Dependencies/integration: tests PP expansion order and that `__COUNTER__` increments on every expansion site. Risks/study notes: useful baseline against the more complex system-header variant.
