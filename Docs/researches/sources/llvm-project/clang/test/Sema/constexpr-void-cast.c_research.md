# Research: sources/llvm-project/clang/test/Sema/constexpr-void-cast.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constexpr-void-cast.c`
Purpose: cross-language test for whether comparing object and function addresses via `(void *)` is allowed in constant expressions. C accepts it except under pedantic ICE rules; C++ rejects it in constant expressions.
Important symbols/config: `f`, `struct S s`, and `_Static_assert(&s != (void *)&f, "")`. Integration role: documents divergence between C constant-expression extensions and C++ reinterpret-cast restrictions. Risks/study notes: diagnostics differ by language and pedantic mode; this is primarily standards-policy coverage.
