# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_collapse_messages.cpp

Source group: `group-005899-6ae3b5b1710e`
Grouped report: `Docs/researches/groups/group-005899-6ae3b5b1710e_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_collapse_messages.cpp`
- **Purpose:** Negative test for `collapse(...)` on `#pragma omp parallel master taskloop`.
- **Important symbols/configuration:** Template `tmain<T, S, N, ST>` plus `main`; runs across default, C++98, and C++11 modes. Uses `expected-note` counts tied to template instantiations.
- **What it validates:** Missing/empty parentheses, non-ICE arguments, non-positive values, duplicate `collapse` clauses, type-name misuse, malformed expressions, extra trailing tokens, and mismatch between collapse depth and actual number of immediately following `for` loops.
- **Dependencies:** OpenMP parser/sema, constant-expression evaluation, template instantiation, and C++ mode-specific diagnostics for bad ICE types.
- **Integration role:** Regression coverage for one of the easiest `taskloop` clauses to mis-parse, especially with dependent expressions and loop-count enforcement.
- **Risks / study notes:** Error multiplicity is intentionally high because template instantiations replay failures. Good file for learning where Clang distinguishes parse errors from semantic “expected N loops” checks.
