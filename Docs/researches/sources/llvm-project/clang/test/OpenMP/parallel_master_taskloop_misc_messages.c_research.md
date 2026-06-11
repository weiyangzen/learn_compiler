# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_misc_messages.c

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_misc_messages.c`
- Purpose: C-mode coverage for basic directive placement, statement form, branch-scope restrictions, generic clause validation, collapse parsing, and simple `private`/`lastprivate`/`firstprivate` syntax.
- Important symbols/config: small helpers `xxx`, `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, and clause-specific mini-tests.
- Dependencies: C front-end OpenMP parsing, `-verify` expected diagnostics, and general OpenMP structured-block rules.
- Integration role: catches parser regressions that are not C++-specific, especially malformed pragmas, extra token handling, invalid labels/gotos across OpenMP regions, and clause arity/value checks like `collapse(n)`.
- Risks: because many tests intentionally stack syntax errors, small parser recovery changes can shift downstream diagnostics.
- Study notes: this file is a good minimal map of directive-level grammar checks before richer C++ semantic rules appear in the `.cpp` companions.
