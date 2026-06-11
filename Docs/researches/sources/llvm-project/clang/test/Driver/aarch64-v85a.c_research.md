# Research: sources/llvm-project/clang/test/Driver/aarch64-v85a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v85a.c`
Purpose: same march parsing coverage for `armv8.5a`/`armv8.5-a`. Important checks are generic CPU, `+v8.5a`, `+neon`, and BE/LE triple mapping. Risk is low individually, but these files are a broad regression net against accidental alias/parser regressions.
