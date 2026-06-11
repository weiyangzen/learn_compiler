# Research: sources/llvm-project/clang/test/Sema/complete-incomplete-pointer-relational-c99.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/complete-incomplete-pointer-relational-c99.c`
Purpose: verifies pre-C11 extension warnings for relational comparisons between pointers to incomplete and complete array types. It runs in C99 and C89 with `-Wc11-extensions`.
Important symbols/config: tentative `int incomplete[]`, complete `int complete[6]`, and `test_comparison_between_incomplete_and_complete_pointer()` compare `&incomplete` and `&complete` using all six operators. Integration role: pins a niche standards-mode rule around relational pointer comparisons. Risks/study notes: only relational operators should warn; equality/inequality are explicitly accepted.
