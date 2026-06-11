# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_linear_messages.cpp

Source group: `group-006010-8b57ee35119d`
Grouped report: `Docs/researches/groups/group-006010-8b57ee35119d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_linear_messages.cpp`
- Purpose: Diagnostic test for `linear` clause parsing and semantics on `teams distribute simd`, especially the distribute-specific rule that only loop iteration variables may appear in `linear`.
- Important symbols/configuration: Early helpers (`xxx`, `test_linear_colons`) probe syntax and step-expression parsing. `test_template` and `test_warn` cover template-instantiated type/step diagnostics, including zero-step warnings. `S1`-`S5`, `h`, and `A::x`/`C::x` provide incomplete-type, non-integral-type, and threadprivate cases. `RUN:` lines also split default diagnostics from OpenMP 5.2-specific verification labels.
- Dependencies: Uses `-verify` and versioned expected diagnostics (`expected`, `omp52`). Depends on OpenMP frontend Sema, not runtime lowering.
- Integration role: Locks in:
  - syntax diagnostics for malformed `linear(...)` and adjacent `allocate(...)`;
  - distribute-directive restriction to loop iteration variables;
  - type checking of linear variables and step expressions;
  - warnings for uninitialized step variables and zero linear steps;
  - threadprivate rejection and template-instantiation behavior.
- Risks: Many tests combine parser recovery with semantic rejection, so changes in recovery can alter the error set/order. The “only loop iteration variables” rule is repeated widely and is easy to break if directive sharing rules are refactored.
- Study notes:
  - The colon-heavy cases intentionally test parser ambiguity between `linear(var:step)` and C++ nested-name syntax like `B::ib`.
  - `test_template<-4, double, int>` demonstrates that even syntactically accepted `linear(ind2:L)` is later rejected because `ind2` is `double`.
  - `test_warn<0>` checks that zero-step detection happens even when the variable is otherwise invalid for this directive.
  - Compared with ordinary `simd` tests, this file is specifically about the stricter `teams distribute simd` semantics.
