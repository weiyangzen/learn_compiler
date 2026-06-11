# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_aligned_messages.cpp

Source group: `group-005902-aff2e6253a13`
Grouped report: `Docs/researches/groups/group-005902-aff2e6253a13_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_aligned_messages.cpp`
Purpose: negative/diagnostic coverage for Clang’s parsing and semantic checks of `#pragma omp parallel master taskloop simd aligned(...)` under both `-fopenmp` and `-fopenmp-simd`. The file is built around `-verify` comments, so the real output contract is the exact error/warning/note stream.

Important symbols/configuration: `B`, `X::x`, global `z`, `C1/C2`, templates `test_template` and `test_warn`, threadprivate `h`, and templated `foomain` create many type/value contexts for the `aligned` clause. The `RUN:` lines exercise C++11 mode with both full OpenMP and simd-only parsing, and `expected-error` / `expected-warning` / `expected-note` annotations pin specific diagnostics such as malformed `:` vs `::`, non-pointer operands, non-ICE alignment expressions, zero/negative alignment, and non-power-of-two warnings.

Dependencies: depends on Clang test harness behavior (`%clang_cc1`, `-verify`) and OpenMP front-end support for `parallel master taskloop simd`. It does not rely on runtime execution; loops are scaffolding for pragma attachment only.

Integration role: this is a regression test for parser + semantic analysis around aligned-clause handling, especially name lookup, type checking, template instantiation diagnostics, and clause-expression constant-evaluation. The template instantiations in `main` ensure delayed diagnostics are emitted during specialization, not only in non-template code.

Risks: brittle by design. Any change in diagnostic wording, note location, clause parsing precedence, or OpenMP spec interpretation can fail the test. A few comments already show ambiguity, e.g. `// FIXME: Should argc really be a pointer?`, which marks behavior that may intentionally change later. Repeated local names like `B` as both type and variable stress lookup rules and can make maintenance error-prone.

Study notes: read this as a catalog of invalid `aligned` forms. Useful clusters are:
- syntax failures: missing parens, empty clause, bad `:` tokenization, ternary/index expressions where a variable name is required;
- semantic type failures: structs/scalars used instead of pointer/array-like operands;
- alignment-expression failures: non-integral, non-constant, zero/negative, non-power-of-two;
- template-time failures: `L`, `LEN`, and reference `j` show when diagnostics are deferred to instantiation.
