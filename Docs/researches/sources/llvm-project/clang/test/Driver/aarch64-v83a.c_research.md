# Research: sources/llvm-project/clang/test/Driver/aarch64-v83a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v83a.c`
Purpose: ensures `armv8.3a`/`armv8.3-a` map to generic CPU plus feature `+v8.3a`, with `+neon` and proper BE/LE triples. Dependencies are just `%clang` plus FileCheck regexes matching `aarch64{{(--)?}}` and `aarch64_be`. Risk is command-line feature ordering and triple spelling changes.
