# Research: sources/llvm-project/clang/test/OpenMP/depobj_messages.cpp

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/depobj_messages.cpp`
Purpose: Semantic/diagnostic coverage for invalid `#pragma omp depobj` usage across OpenMP 5.0, 5.1, 5.2, and 6.0 mode selection, again under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: The RUN lines use version-specific verify prefixes `omp50`, `omp51`, `omp52` plus generic `expected`. The file first tests failure before `omp_depend_t` is declared, then uses `typedef void *omp_depend_t;` for the remaining cases. `tmain<T>` and `main` duplicate many bad forms to ensure both template-instantiation diagnostics and non-template parsing/semantics are covered.

Dependencies/integration role: This is a parser/Sema contract test for OpenMP depobj clauses. It checks missing depobj expressions, wrong types (`int` instead of `omp_depend_t`), invalid clauses (`allocate`, `untied`, `seq_cst`), malformed `update(...)`, illegal clause combinations, immediate-substatement restrictions, version-dependent `destroy` requirements, and allowed `depend`/`update` kinds.

Risks: The file intentionally depends on exact wording and version gating of diagnostics, so any parser recovery change or standard-interpretation update will require synchronized test updates. Some lines stack multiple expected errors/warnings, making failures noisy and harder to localize.

Study notes: This is the best prompt-local map of depobj grammar rules: exactly one of `depend`, `destroy`, or `update`; depobj operand must be an lvalue of `omp_depend_t` type; and the directive cannot appear as an immediate substatement. It also captures the OpenMP 5.2 change where `destroy` expects an argument-like form on the construct.
