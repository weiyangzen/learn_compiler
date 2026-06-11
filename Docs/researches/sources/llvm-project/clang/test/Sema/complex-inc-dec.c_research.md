# Research: sources/llvm-project/clang/test/Sema/complex-inc-dec.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/complex-inc-dec.c`
Purpose: checks that pre/post `++` and `--` on complex objects are accepted only as a C2y extension in C99 mode. It is a pure warning-policy test.
Important symbols/config: `func()` applies all four operators to `_Complex float`, `_Complex double`, and `_Complex long double`. Integration role: keeps extension gating and warning text stable for recently standardized behavior. Risks/study notes: no type-system variety beyond floating complex types; the main thing to study is standards-mode policy.
