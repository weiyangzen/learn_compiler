# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_proc_bind_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_proc_bind_messages.cpp`
Purpose: diagnostic coverage for `proc_bind(...)` on `parallel for`, with OpenMP 5.0 vs 5.1 acceptance of `primary`.

Important symbols/configuration: RUN lines use `verify=omp50,omp51`; tests malformed syntax, duplicate `proc_bind`, invalid identifiers, and valid `master/close/spread` usage, plus `primary` in 5.1 expectations.

Dependencies/integration: depends on versioned enum-like clause parsing and duplicate-clause enforcement.

Risks/study notes: small but version-sensitive. Main takeaway is the accepted keyword set changed across spec versions.
