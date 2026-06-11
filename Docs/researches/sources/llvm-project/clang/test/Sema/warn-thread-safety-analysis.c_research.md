# Research: sources/llvm-project/clang/test/Sema/warn-thread-safety-analysis.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-thread-safety-analysis.c`
Major regression suite for Clang’s thread-safety attributes in C, including guarded variables, pointer guarding, lock ordering, scoped cleanup unlocks, reentrant capabilities, late-parsed attributes, and function-pointer members with lock annotations. Key symbols are the attribute macros (`GUARDED_BY`, `EXCLUSIVE_LOCK_FUNCTION`, `LOCKS_EXCLUDED`, etc.), `Mutex` / `Foo` / `FPOps`, and many expected warnings around missing locks, wrong unlock modes, and order inversion. Risks/study notes: this file exercises deep attribute parsing and alias modeling, including cleanup-based unlocks and dependent expressions that are easy places for analyzer regressions.
