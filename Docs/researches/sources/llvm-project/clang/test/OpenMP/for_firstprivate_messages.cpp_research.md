# Research: sources/llvm-project/clang/test/OpenMP/for_firstprivate_messages.cpp

Source group: `group-005868-b1b2b1027166`
Grouped report: `Docs/researches/groups/group-005868-b1b2b1027166_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_firstprivate_messages.cpp`
Purpose: semantic/parser diagnostics test for invalid and valid uses of `firstprivate` on `#pragma omp for`, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `RUN:` lines use `-verify` and `-Wuninitialized`; diagnostics are encoded inline with `expected-error`/`expected-note`.
- Type set is intentionally varied:
  - `S1` incomplete type.
  - `S2` copyable class with static members.
  - `S3` copy construction blocked from `const`.
  - `S4`/`S5` private copy constructors.
  - `S6` public copy constructor.
- `h` and `A::x` are marked `threadprivate`; `B::x` aliases `A::x` through `using`, testing namespace alias handling.
- `foomain<I,C>` is a template that replays many cases in dependent context; `main` repeats them in non-template context; `bar` tests array parameter handling.

Dependencies/integration role:
- Exercises Clang’s OpenMP parser and semantic analysis for clause syntax, variable eligibility, storage-class rules, copyability checks, loop-variable restrictions, clause conflicts (`private`/`reduction`/`lastprivate` with `firstprivate`), and handling of arrays, references, statics, namespace-qualified names, and threadprivate variables.
- Also checks directive/clause compatibility by rejecting `safelen` on `omp for`.
- The template instantiation note at the `foomain<S4, S5>` call verifies delayed diagnostics through template instantiation.

Risks:
- Diagnostic tests are tightly coupled to exact wording and note locations; even small wording changes can break them.
- Multiple failures are stacked on single pragmas, so parser recovery changes may shift which diagnostics appear first.
- The file is broad but shallow: it covers many invalid shapes, not deep combinations of nested constructs.

Study notes:
- The file’s main value is the matrix of “what counts as a variable eligible for `firstprivate`”: shared variables and copyable objects are accepted; incomplete, threadprivate, predetermined-private, reduction, or non-copyable/private-copy types are rejected.
- The contrast between `ba`/`da` being OK and `ca` failing highlights array element copy-constructibility as the deciding rule.
- `j` (`int &j = i`) demonstrates that references are accepted when the referenced entity satisfies sharing rules.
