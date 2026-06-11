# Research: sources/llvm-project/clang/test/Driver/fsanitize-memory-param-retval.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-memory-param-retval.c`
Verifies that `-fno-sanitize-memory-param-retval` is accepted and forwarded for MSan/KMSan-capable targets, and that malformed `=1` syntax is rejected. This is a frontend-option plumbing test with target coverage.
