# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderxt81.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderxt81.c`
Purpose: verifies `thunderxt81` keeps the same minimal legacy feature set as `thunderx`. Important dependency/configuration points are `aarch64-registered-target`, `%clang`, and strict `FileCheck` matching of six rows only. Integration role: confirms multiple CPU spellings share the intended baseline behavior. Risk/study note: duplicate-looking tests like this mainly defend alias tables.
