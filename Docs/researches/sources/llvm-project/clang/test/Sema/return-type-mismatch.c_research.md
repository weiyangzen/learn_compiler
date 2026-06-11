# Research: sources/llvm-project/clang/test/Sema/return-type-mismatch.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/return-type-mismatch.c`
Separates `-Wreturn-type` from `-Wreturn-mismatch`. It checks value-vs-void return statement mismatches and CFG “may fall off end” warnings under different warning enablements. Useful for understanding Clang’s split between statement-local and path-sensitive return diagnostics.
