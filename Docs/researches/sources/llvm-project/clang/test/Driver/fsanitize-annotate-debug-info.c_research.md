# Research: sources/llvm-project/clang/test/Driver/fsanitize-annotate-debug-info.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-annotate-debug-info.c`
Validates set-like merging semantics for `-fsanitize-annotate-debug-info` and `-fno-sanitize-annotate-debug-info`, especially expansion of the pseudo-group `undefined`. The important contract is last-option-wins at both whole-set and subset level, yielding explicit sanitized lists in cc1; risk lies in correctly composing enable/disable masks.
