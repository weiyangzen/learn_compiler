# Research: sources/llvm-project/clang/test/FixIt/fixit-pragma-attribute.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-pragma-attribute.c`
Purpose: checks subject-set completion text for malformed `#pragma clang attribute push` in C mode. Symbols/config: `abi_tag("a")`, expected `apply_to = any(function, record(unless(is_union)), variable)`. Deps/integration: pragma parser and attribute subject matcher. Risks/study: language mode matters; C should not suggest C++-only subjects.
