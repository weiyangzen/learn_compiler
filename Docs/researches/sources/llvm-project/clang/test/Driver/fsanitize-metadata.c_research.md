# Research: sources/llvm-project/clang/test/Driver/fsanitize-metadata.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-metadata.c`
Tests parsing and set algebra for `-fexperimental-sanitize-metadata={covered,atomics,all}` with corresponding negative forms. The driver should emit the minimal surviving subset and reject bad values; this is an experimental feature gate and precedence test.
