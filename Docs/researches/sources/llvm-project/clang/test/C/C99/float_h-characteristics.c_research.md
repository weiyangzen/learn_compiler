# Research: sources/llvm-project/clang/test/C/C99/float_h-characteristics.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/C/C99/float_h-characteristics.c`
Purpose: checks availability of `DECIMAL_DIG` and `FLT_EVAL_METHOD` across C99/C89 and strict/non-strict modes. Symbols/config: `<float.h>`, `EXPECT_DECIMAL_DIG`, `EXPECT_FLT_EVAL_METHOD`, `__STRICT_ANSI__`. Deps/integration: header macro policy. Risks/study notes: comments note a historical Clang 16 fix where `FLT_EVAL_METHOD` leaked into strict C89.
