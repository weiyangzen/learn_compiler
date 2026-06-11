# Research: sources/llvm-project/clang/test/Driver/darwin-asan-nofortify.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-asan-nofortify.c`
- Purpose: checks that ASan disables `_FORTIFY_SOURCE` on Darwin during preprocessing.
- Important config: `-E -dM -fsanitize=address -target x86_64-darwin`; expected macro `#define _FORTIFY_SOURCE 0`.
- Integration role: preprocessor-visible sanitizer environment adjustment.
- Risk/study note: simple macro contract with libc/header implications.
