# Research: sources/llvm-project/clang/test/Sema/conversion-64-32.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/conversion-64-32.c`
Purpose: tests `-Wshorten-64-to-32` on Darwin x86_64, including scalar returns and an expression result. It also confirms no warning for a vector conversion and for a promoted arithmetic expression narrowed to `char` in a safe-looking pattern.
Important symbols/config: `test0`..`test3`, vector typedefs `int4` and `long2`. Integration role: narrow warning-policy regression for the dedicated 64-to-32 warning group. Risks/study notes: this is target-width specific and intentionally smaller in scope than generic `-Wconversion`.
