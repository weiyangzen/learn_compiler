# Research: sources/llvm-project/clang/test/OpenMP/for_schedule_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_schedule_messages.cpp`
Purpose: negative semantic coverage for `schedule(...)` on `omp for`, including modifiers, chunk expressions, duplicate clauses, and OpenMP 4.5 vs 5.0 rule differences.

Important symbols/configuration: `RUN:` lines split `omp45` and `omp50`. `tmain<T,S,N,ST>` injects template-dependent chunk expressions and invalid values. Tests cover bare `schedule`, malformed parentheses, modifier syntax (`monotonic`, `nonmonotonic`, `simd`), invalid combinations, duplicate clauses, and `ordered` conflicts.

Dependencies: OpenMP parser/semantic analysis, constant-expression evaluation, template instantiation, and `-verify` diagnostics. `foobool`, template parameters, and `S1` are used to force non-constant, non-value, or invalid-type cases.

Integration role: guards the parser and Sema logic for schedule kind selection, modifier placement, positive chunk requirements, and spec rules like `nonmonotonic` only pairing with `dynamic`/`guided`, plus incompatibility with `ordered`.

Risks: version-conditioned wording is easy to break because OpenMP 4.5 and later differ in accepted syntax and diagnostics. The file heavily relies on parser recovery, so unrelated parse changes can cascade into note-count mismatches.

Study notes: separate three layers when reading: syntax shape, chunk-expression validity, and semantic compatibility between modifiers/kind/other clauses. The template instantiations ensure errors survive dependent parsing.
