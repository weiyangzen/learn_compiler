# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_reduction_messages.cpp

Source group: `group-006006-01da8d1073d3`
Grouped report: `Docs/researches/groups/group-006006-01da8d1073d3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_reduction_messages.cpp`
Purpose: semantic/diagnostic coverage for `reduction(...)` on `teams distribute parallel for simd`, across OpenMP 4.5, 5.1, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `RUN:` matrix exercises language modes (`default`, `-std=c++98`, `-std=c++11`) and OpenMP versions.
- The file uses `-verify=expected,omp45|omp51|omp52|omp60` to encode version-specific diagnostics.
- Helper symbols are intentionally crafted to trigger different reduction failures:
  - `S1` incomplete type, `S2` with private `operator+`, `S3` custom arithmetic, `S4`/`S5` private constructors, `S6` lacking viable assignment from reduced form.
  - globals and constants `a`, `b`, `ba`, `c`, `ca`, `f`, `h`, `k`, `o`.
  - `#pragma omp threadprivate(h)` and namespace alias `B::x` test threadprivate rejection.
  - references `j`, `p`, `r`, `q` test “same object in all threads” and const-reference cases.
- `xxx()` intentionally keeps one uninitialized-variable warning on a reduction variable.
- `tmain<T>()` duplicates most checks in template context for both `int` and `float`, forcing instantiation-sensitive diagnostics.
- Version-specific expectations include:
  - `-` reduction operator deprecated in OpenMP 5.2.
  - `-` no longer listed as a valid builtin reduction identifier in OpenMP 6.0 diagnostics.
  - `reduction(task, + : m)` rejected on this simd-containing construct in 5.1+.

Dependencies:
- Clang parser/sema OpenMP implementation and its diagnostic text.
- Standard C++ access control, overload resolution, constness, references, and template instantiation rules.

Integration role:
- Acts as a negative-test suite for OpenMP reduction clause parsing and semantic validation on one of the most combined constructs Clang supports.
- Encodes expected cross-version behavior changes without needing runtime execution.

Risks:
- Very sensitive to diagnostic wording and note placement.
- Dense overlapping failures mean one parser/sema change can shift cascaded diagnostics and break many expectations.
- Template duplication increases coverage but also amplifies maintenance noise.

Study notes:
- The file is organized as a taxonomy of invalid reduction cases: syntax, bad identifier, non-value operands, incomplete/const/shared/threadprivate objects, operator/constructor accessibility, duplicate entries, and reference identity violations.
- The version tags are as important as the code: they document spec drift directly in test form.
