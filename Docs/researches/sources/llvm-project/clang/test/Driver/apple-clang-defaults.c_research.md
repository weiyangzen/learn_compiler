# Research: sources/llvm-project/clang/test/Driver/apple-clang-defaults.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/apple-clang-defaults.c`
Purpose: vendor-specific test asserting Apple Clang does not default to in-process cc1, while explicit `-fintegrated-cc1` does. Integration role: protects Apple-vendor driver default behavior. Dependency is `REQUIRES: clang-vendor=com.apple.clang`.
