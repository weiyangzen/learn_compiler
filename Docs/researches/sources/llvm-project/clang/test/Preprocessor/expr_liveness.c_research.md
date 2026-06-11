# Research: sources/llvm-project/clang/test/Preprocessor/expr_liveness.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/expr_liveness.c`
Purpose: verifies short-circuit and conditional liveness suppress division-by-zero and `-Wundef` diagnostics in dead PP subexpressions, but not in live ones. Important symbols/configuration: `MACRO_0/1`, nested ternaries, `#ifdef NO_ERRORS` switch. Dependencies: PP constant evaluator with liveness tracking. Integration role: important for practical use of guard macros in `#if`. Risks: evaluator refactors can accidentally evaluate dead operands. Study notes: one branch intentionally should fail when `NO_ERRORS` is absent.
