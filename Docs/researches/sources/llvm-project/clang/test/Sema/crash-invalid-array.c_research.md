# Research: sources/llvm-project/clang/test/Sema/crash-invalid-array.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/crash-invalid-array.c`
Purpose: regression for invalid/incomplete array handling that previously crashed. It checks subscript rejection on pointer-to-incomplete-array and rejection of unbound VLAs in function definitions.
Important symbols/config: `main`, `foo`..`foo4`, pointer `int (*p)[] = x;`. Integration role: robustness + semantic validation around malformed array types. Risks/study notes: the incomplete-type subscript error and the repeated “must be bound in function definition” diagnostics are the main contracts.
