# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_linear_messages.cpp

Source group: `group-005865-91906d70b2f6`
Grouped report: `Docs/researches/groups/group-005865-91906d70b2f6_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_linear_messages.cpp`
Purpose: diagnostic coverage for the `linear` clause on `distribute simd`, including OpenMP 5.2 syntax extensions for modifiers and `step(...)`.

Important symbols/configuration:
- `test_linear_colons()` stresses colon parsing, nested-name-specifier ambiguities, and non-loop-variable rejection.
- `test_template<L,T,N>()` and `test_warn<LEN>()` cover template-dependent step/type analysis and zero-step warnings.
- `S1`..`S5`, `h`, and `A::x` mirror the lastprivate test’s type/threadprivate edge cases.
- `OMP52`-guarded blocks add modifier parsing checks: `val`, `step(expr)`, duplicate modifiers, malformed `step`.

Dependencies/integration role:
- Validates the front-end rule that `distribute` directives only permit loop iteration variables in `linear`.
- Checks type restrictions: linear variables must be integral or pointer-like; step expressions must parse and type-check cleanly.
- Confirms interplay with `target`, `teams`, and nested `parallel` contexts.

Risks:
- This file is sensitive to parser recovery details because many failures stack clause syntax and semantic errors on one line.
- The OpenMP 5.2 branch is especially fragile; modifier grammar changes or new recovery heuristics will move diagnostics.
- Template cases can change if constant-folding or dependent-type diagnostics are reordered.

Study notes:
- The most important semantic distinction is that `distribute simd` is stricter than `parallel for simd`: only iteration vars may be `linear` here.
- `test_warn<0>()` documents a warning-only path for zero linear steps.
- The `allocate(...)` junk clauses are deliberate parser-noise tests to ensure `linear` diagnostics remain stable when later clauses are malformed too.
