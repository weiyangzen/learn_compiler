# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_messages.cpp

Source group: `group-005856-2c25655ab18f`
Grouped report: `Docs/researches/groups/group-005856-2c25655ab18f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_messages.cpp`
- Purpose: exhaustive diagnostics test for `reduction(...)` on `distribute parallel for`, spanning OpenMP 4.5, 5.0, 5.2, and 6.0, plus C++98/C++11 and `-fopenmp-simd`.
- Important symbols: `xxx()` checks uninitialized-variable warnings on reduction items; `foobar(int &)` is a valid reference reduction case; classes `S2`..`S6`, forward-declared `S1`, threadprivate `h`, aliases `p/j/q/r`, arrays, const objects, and static members are all designed to trigger distinct semantic failures.
- Coverage: malformed syntax, missing `:`, invalid reduction identifiers, OpenMP-version-specific deprecation of `-` reductions, incomplete types, const-qualified variables, shared/static/threadprivate objects, inaccessible operators/constructors, non-arithmetic `min/max`, invalid operands like `^` on `float`, duplicate reduction items, and reference aliases that do not denote the same object in all threads.
- Dependencies/configuration: `RUN:` matrix is large because wording and legality differ by standard version; `omp45/50/52/60` expectation tags capture those deltas. Target/teams nesting is included for most cases, so mapping/trivially-copyable warnings also surface.
- Integration role: this is a front-end conformance net for reduction clause analysis on the combined directive, covering parser recovery, overload resolution, type traits, access control, data-sharing rules, and version gating.
- Risks: extremely sensitive to diagnostic text, overload-resolution notes, and spec churn. It also mixes warnings and errors from OpenMP analysis, C++ semantic analysis, and target mapping, so unrelated front-end changes can shift expectations.
- Study notes: read this by category rather than top-to-bottom: syntax recovery first, then identifier/operator legality, then object-category restrictions, then alias/reference consistency rules. It is effectively the semantic specification for this clause in test form.
