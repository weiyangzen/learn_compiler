# Research: sources/llvm-project/clang/test/OpenMP/stripe_messages.cpp

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/stripe_messages.cpp`
Purpose: negative semantic/parser suite for `#pragma omp stripe`. Important symbols/config: malformed `sizes` clauses, duplicate/misplaced clauses, missing loops, mismatch between number of sizes and loop nest depth, non-invariant bounds, interaction with `omp for collapse`, invalid condition forms, non-integral size expressions, and template-instantiation diagnostics through `templated_func*`; also regression for undeclared identifier `a` in namespace `GH139433`. Dependencies: OpenMP parser, semantic analysis, template diagnostics, combined-directive validation. Integration role: defines the user-facing diagnostic surface for stripe and its composition rules. Risks/study notes: key policy points are “`sizes` required exactly once,” “statement must be a for loop,” and “size arguments must be strictly positive integral values, including after template instantiation.”
