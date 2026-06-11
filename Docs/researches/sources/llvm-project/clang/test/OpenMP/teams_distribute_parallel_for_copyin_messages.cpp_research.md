# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_messages.cpp

Source group: `group-005992-a7ec404178b9`
Grouped report: `Docs/researches/groups/group-005992-a7ec404178b9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_messages.cpp`
- Purpose: semantic/diagnostic test for the `copyin` clause on `target teams distribute parallel for`.
- Configuration: compiled with `-fopenmp` and `-fopenmp-simd`, using inline expected diagnostics and `-ferror-limit 100` to keep all failures visible.
- Important symbols: threadprivate globals `h`, `k`, `l`, `m`, namespace `A::x`, alias `B::x`, template `ST<T>::s`, and classes `S2`..`S5` crafted to test assignment accessibility and copy semantics.
- Dependencies visible in source: Sema checks for threadprivate eligibility, variable-name parsing, class assignment accessibility, namespace lookup, and value-vs-type discrimination.
- Integration role: ensures Clang enforces `copyin` syntax and semantics: variables only, must be `threadprivate`, and assignment used for copy must be accessible. It also catches invalid expressions, incomplete type names, and non-threadprivate statics/template statics.
- Risks: wording for access-control diagnostics and threadprivate enforcement is user-facing and tightly matched; changes in lookup or overload note formatting can cause churn.
- Study notes: the key rule being exercised is that `copyin` is about copying master-thread values of existing `threadprivate` objects into worker threads, so plain locals, arbitrary expressions, and non-threadprivate statics are rejected even if otherwise assignable.
