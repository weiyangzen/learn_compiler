# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_num_tasks_messages.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_num_tasks_messages.cpp`
- Purpose: Sema test for `num_tasks(...)` clause parsing and validation on `taskloop simd`.
- Important coverage: missing parentheses, malformed expressions, duplicate `num_tasks`, non-value names, positivity requirement, and mutual exclusion with `grainsize`.
- Key symbols: templated `tmain` and `main` duplicate the same scenarios in dependent and non-dependent contexts; `foobool` and ternaries ensure arbitrary scalar expressions are accepted when well-formed.
- Dependencies: parser/Sema only.
- Integration role: Acts as a narrow contract for one taskloop partitioning clause and its interaction with other task partition controls.
- Risks/study notes: Small but high-value: if `num_tasks` parsing or clause-conflict checks change, this file should move immediately. It pairs naturally with `priority_messages` and `safelen_messages` as single-clause parser tests.
