# Research: sources/llvm-project/clang/test/Driver/aarch64-v87a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v87a.c`
Purpose: same matrix for `armv8.7a`/`armv8.7-a`. Dependencies are `%clang` and FileCheck only; integration role is to ensure the driver’s feature mapping produces `+v8.7a` with correct endian-specific triples. Risk is mostly duplication maintenance across the ISA-version ladder.
