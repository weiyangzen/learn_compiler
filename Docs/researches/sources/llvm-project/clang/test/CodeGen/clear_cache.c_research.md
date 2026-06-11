# Research: sources/llvm-project/clang/test/CodeGen/clear_cache.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/clear_cache.c`
- Purpose: verifies frontend lowering of `__builtin___clear_cache`.
- Important symbols/configuration: global `buffer[32]`; `main` calls the builtin over `[buffer, buffer+32)`.
- Dependencies/integration: checks direct lowering to `@llvm.clear_cache.p0`.
- Risks/study notes: backend-specific expansion is deliberately out of scope; this file only guards the frontend intrinsic mapping.
