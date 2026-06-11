# Research: sources/llvm-project/clang/test/Driver/fsanitize-metadata-ignorelist.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-metadata-ignorelist.c`
Ensures `-fexperimental-sanitize-metadata-ignorelist=` is forwarded only when `-fexperimental-sanitize-metadata=` is also active. Without metadata instrumentation, the driver warns and omits the flags; this is a narrow conditional-pass-through test.
