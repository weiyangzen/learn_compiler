# Research: sources/llvm-project/clang/test/OpenMP/target_teams_is_device_ptr_messages.cpp

Source group: `group-005975-2a2004e356fd`
Grouped report: `Docs/researches/groups/group-005975-2a2004e356fd_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_is_device_ptr_messages.cpp`
Purpose: diagnostics test for `is_device_ptr` on `#pragma omp target teams`, covering syntax errors, operand-type restrictions, and clause interaction rules.

Important symbols/configuration: `SA::func`, template `tmain<T, I>`, `main`, and annotated diagnostics using `expected`, `omp4`, and `expected-note`. Accepted operands include `k`, `z`, `aa`, `raa`, `g`, `rg`, `h`, `rh`, and `da`; rejected operands include scalars/references-to-scalars (`i`, `j`, `d`), object types (`e`, `g` in template/main), undeclared names, and malformed expressions. It also checks conflicts with `map`, `firstprivate`, and `private`.

Dependencies: Clang parser/semantic diagnostics for OpenMP 4.5 and later. RUN lines use both `-fopenmp` and `-fopenmp-simd`, with version-gated verification labels (`omp4`).

Integration role: enforces the front-end rules that `is_device_ptr` accepts only pointers, arrays, references to pointers, or references to arrays; that a variable cannot be both mapped and marked `is_device_ptr` in the same construct; and that `firstprivate`/`private` conflict with `is_device_ptr` under the tested OpenMP version rules.

Risks: like other diagnostics tests, it is brittle to wording and note-placement changes. The same concept is exercised in struct, template, and non-template contexts, so semantic-rule changes may require synchronized updates across many expectations.

Study notes: this file complements the AST-print test by defining the invalid surface area. In particular, the `map(ps->a)` and `is_device_ptr(ps)` cases document that Clang tracks pointer/section aliasing across clauses, not just simple variable-name duplication.
