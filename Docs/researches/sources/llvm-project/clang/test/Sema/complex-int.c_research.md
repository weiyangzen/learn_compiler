# Research: sources/llvm-project/clang/test/Sema/complex-int.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/complex-int.c`
Purpose: regression suite for complex integer arithmetic, conversions, switch constraints, unary operators, increment, and constant folding in array bounds. It deliberately mixes GNU `__complex__` and C99 `_Complex` spellings.
Important symbols/config: `a`, `Tester`, `test3`..`test5`, and file-scope arrays `i1`..`f5` are central. Integration role: covers less-common complex-integer semantics that can regress separately from floating-complex handling. Risks/study notes: `~` on complex types, `switch` rejection, and “fold” warnings on non-ICE bounds are the high-signal cases.
