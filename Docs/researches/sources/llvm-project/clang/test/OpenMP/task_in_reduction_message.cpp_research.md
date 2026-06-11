# Research: sources/llvm-project/clang/test/OpenMP/task_in_reduction_message.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_in_reduction_message.cpp`
- Purpose: negative/compatibility Sema coverage for `in_reduction`, including syntax errors, reduction-id validity, matching against enclosing `task_reduction`, deprecated `-` behavior, type rules, threadprivate/shared/const restrictions, and array-section inference.
- Important configuration: version-split expectations for pre-6.0, 5.2, and 6.0; duplicated across `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: declared allocators, custom `declare reduction(red:int:...)`, several helper classes (`S1`-`S6`), threadprivate vars, templates `tfoobar5`, and many reference/array aliases.
- Integration role: serves as the main conformance matrix for task reduction semantics on the front end.
- Risks/study notes: large and intentionally repetitive because it covers many orthogonal failure modes; use it as a guide to reduction-object eligibility and versioned operator support.
