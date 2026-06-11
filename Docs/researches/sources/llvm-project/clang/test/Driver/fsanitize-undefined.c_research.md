# Research: sources/llvm-project/clang/test/Driver/fsanitize-undefined.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-undefined.c`
Core UBSan driver test covering `undefined` expansion, partial disablement, Windows dependent libraries, vptr restrictions with `-fno-rtti`, integer/implicit-conversion subset aliases, bounds expansion, float-divide-by-zero, and function sanitizer rules. This file is effectively the baseline specification for many UBSan-related driver sets and platform-specific runtime linkage.
