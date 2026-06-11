# Research: sources/llvm-project/clang/test/Driver/at_file_missing.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/at_file_missing.c`
Purpose: ensures arguments beginning with `@` are preserved literally when not response files, while actual `@file` arguments are still expanded. Integration role: protects response-file parsing boundaries; includes AIX-specific linker-path formatting.
