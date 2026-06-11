# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_if_messages.cpp

Source group: `group-005994-034e67299cb5`
Grouped report: `Docs/researches/groups/group-005994-034e67299cb5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_if_messages.cpp`

Purpose: semantic/parser diagnostics test for `#pragma omp teams distribute parallel for if(...)`. It verifies both syntax errors and clause-rule enforcement for the combined directive, under `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `// RUN:` lines use `-verify` and `-Wuninitialized`; expected diagnostics are embedded inline.
- Small helpers: `foo()`, `foobool(int)`, `xxx(int)`, forward declaration `struct S1`, and template `tmain(T argc, S **argv)`.
- `xxx()` specifically checks that an uninitialized local `cond` used in the `if` clause triggers the normal C/C++ warning path even inside OpenMP pragma parsing.

Dependencies and integration role:
- Depends on Clang’s OpenMP pragma parser, semantic analysis for clause expressions, name-modifier rules, duplicate-clause detection, and ordinary C++ expression diagnostics.
- The file covers both template and non-template contexts, ensuring delayed/templated parsing still reports the intended OpenMP-specific errors.
- It acts as a front-end regression net complementary to the codegen test: this file proves invalid forms are rejected before lowering.

Rules and cases being tested:
- Basic malformed syntax: missing `(`, empty `if()`, missing `)`, extra trailing `)`, junk tokens, and malformed expressions like `argc argc` or `1 0`.
- Value-category and name lookup issues: `if(S)` / `if(S1)` reject type names as non-values; `if(parallel` without proper modifier syntax resolves as undeclared identifier use.
- Duplicate clause rules: multiple plain `if` clauses are rejected.
- Name-modifier support: `if(parallel: argc)` is accepted, `if(for: argc)` and `if(distribute: argc)` are rejected for this directive.
- Modifier interaction rules: a prior `if(parallel: ...)` forbids another `if(parallel: ...)` and also forbids an unqualified later `if(argc)`.
- Expression acceptance: ternary on `argv[...]`, `foobool(argc)`, and arithmetic like `argc + z` are treated as valid clause expressions.

Risks:
- Diagnostic wording is asserted exactly, so any wording cleanup or note relocation will require test updates.
- Some cases intentionally rely on parser recovery after bad tokens; such tests can be fragile when parser recovery changes.
- Template cases can fail differently if dependent-expression handling shifts, so these checks pin down current behavior tightly.

Study notes:
- This file is mainly about clause grammar and directive-specific legality, not loop semantics.
- The most OpenMP-specific detail is the `parallel:` name modifier handling: allowed here, but only once, and it changes what additional `if` clauses are permitted.
- The uninitialized-variable case is useful because it confirms OpenMP clause expressions still flow through normal expression analysis and warnings.
