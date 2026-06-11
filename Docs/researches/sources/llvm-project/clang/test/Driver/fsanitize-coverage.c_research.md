# Research: sources/llvm-project/clang/test/Driver/fsanitize-coverage.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-coverage.c`
Exhaustive sanitization coverage test for legacy and modern `-fsanitize-coverage=` forms: coverage type selection, deprecated aliases, extra features (`trace-pc`, `trace-cmp`, `indirect-calls`, `stack-depth`, `pc-table`, inline counters/flags), masking with `-fno-sanitize-coverage`, and compatibility with many sanitizers including `cfi`, `kcfi`, `safe-stack`, and `shadow-call-stack`. It is effectively the driver specification for sanitizer coverage lowering, with significant risk around option composition and deprecation warnings.
