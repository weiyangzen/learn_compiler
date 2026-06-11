# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_reduction_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_reduction_messages.cpp`
Purpose: broad semantic coverage for `reduction(...)` on `target parallel for`, across OpenMP 4.5, 5.1, 5.2, and 6.0, including operator validity, data-sharing rules, user-defined operator availability, and allocator interactions.

Important symbols/configuration: allocator handles, `xxx`/`foobar` for uninitialized/reference cases, and a large type zoo `S1`..`S6`, globals `a/b/c/h/k/o`, and template `tmain<T>` drive many sema branches. The tests cover malformed clause grammar, invalid identifiers, const and incomplete types, threadprivate variables, static members, non-arithmetic `min/max`, deprecated `-` reduction in 5.2, duplicate variables, reference aliasing that does not name the same object across threads, and reduction combined with enclosing `parallel` data-sharing attributes.

Dependencies/integration role: this is a major front-end regression suite for reduction analysis on combined target/parallel/for. It depends only on `-verify`, not runtime lowering.

Risks/study notes: expectation groups show real spec evolution, notably OpenMP 6.0 dropping `-` from the built-in identifier list and 5.2 deprecating minus reductions. The file is a strong map of how Clang ties reduction legality to copy construction, assignment, operator lookup, sharing rules, and array-section support.
