# Research: sources/llvm-project/clang/test/Lexer/bitint-constants.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/bitint-constants.c`
Purpose: comprehensive C2x test for `_BitInt` literal suffix parsing, preprocessor arithmetic, typing, and diagnostics. Important symbols/config: covers `wb`/`uwb` across decimal/hex/binary/octal, separators, `_Static_assert`, `__builtin_types_compatible_p`, overflow in preprocessor conditionals, and `BITINT_MAXWIDTH` bounds. Dependencies/integration: spans lexer, PP constant evaluation, semantic typing, and target-dependent max-width behavior (`aarch64`). Risks/study notes: PP arithmetic still uses `[u]intmax_t`, so suffix semantics differ between compile-time expressions and PP conditionals.
