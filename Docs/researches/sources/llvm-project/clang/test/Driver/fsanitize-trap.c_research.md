# Research: sources/llvm-project/clang/test/Driver/fsanitize-trap.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-trap.c`
Verifies `-fsanitize-trap` expansion for `undefined` and legacy `-fsanitize-undefined-trap-on-error`, plus selective removal via `-fno-sanitize-trap=signed-integer-overflow`. It ensures trap mode suppresses recover mode and materializes the full explicit trap set.
