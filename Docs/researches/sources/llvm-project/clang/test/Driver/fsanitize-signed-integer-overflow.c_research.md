# Research: sources/llvm-project/clang/test/Driver/fsanitize-signed-integer-overflow.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-signed-integer-overflow.c`
Documents a special rule: `-fwrapv` / `-fno-strict-overflow` removes signed-integer-overflow from `-fsanitize=undefined` expansion, but does not affect explicit `-fsanitize=signed-integer-overflow`, and trap expansion still includes it. This is an important semantic edge in sanitizer set construction.
