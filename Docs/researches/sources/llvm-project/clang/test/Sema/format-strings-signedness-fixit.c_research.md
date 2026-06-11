# Research: sources/llvm-project/clang/test/Sema/format-strings-signedness-fixit.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-signedness-fixit.c`
Purpose: verifies `-Wformat-signedness` fix-it rewriting for `printf` specifiers. Important symbols/config: two-stage run copies to `%t`, applies `-fixit`, then re-parses with `-Werror`, and `FileCheck` validates rewritten formats; integration role is diagnostic-to-edit pipeline coverage, not just warning emission; risk/study note: enum underlying-type handling is part of the fix target and is platform-sensitive.
