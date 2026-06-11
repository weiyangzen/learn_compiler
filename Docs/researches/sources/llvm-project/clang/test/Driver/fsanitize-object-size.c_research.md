# Research: sources/llvm-project/clang/test/Driver/fsanitize-object-size.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-object-size.c`
Checks that `object-size` sanitization is suppressed at `-O0` with a warning when explicitly requested, but included at higher optimization levels and under trap modes. This guards a driver optimization-policy rule rather than pure flag forwarding.
