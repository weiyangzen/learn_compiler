# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-include-absolute.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-include-absolute.c`
Purpose: verifies non-portable include-path warning for absolute `#import` with wrong casing. Important symbols/config: split-file creates `header.h`, then `tu.c` imports `"DIR/Header.h"` and expects a fix-it to the on-disk lowercase form. Dependencies/integration: requires case-insensitive filesystem behavior and absolute-path normalization. Risks/study notes: path canonicalization must preserve enough spelling info to suggest a corrected absolute include.
