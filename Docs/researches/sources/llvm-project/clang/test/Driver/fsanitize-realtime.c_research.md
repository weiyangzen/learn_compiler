# Research: sources/llvm-project/clang/test/Driver/fsanitize-realtime.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-realtime.c`
Support and compatibility test for the realtime sanitizer across Apple platforms and Linux, with explicit rejection on OpenBSD and conflicts with `thread`, `address`, `memory`, `undefined`, and `type`. It documents a target/runtime matrix and mutual-exclusion policy.
