# Research: sources/llvm-project/clang/test/Sema/clear_cache.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/clear_cache.c`
Purpose: validates the signature of `__builtin___clear_cache`, specifically that Clang accepts `void *` parameters and warns on discarded `const`. The comment documents an old Clang/GCC mismatch.
Important symbols/config: `test()` calls the builtin with `&n` and with `(const void *)&n`; the latter must warn twice for qualifier discard. Integration role: locks the builtin’s parameter types and qualifier diagnostics. Risks/study notes: because it depends on exact warning wording/count, signature or qualifier-conversion changes will surface here quickly.
