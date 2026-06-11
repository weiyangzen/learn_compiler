# Research: sources/llvm-project/clang/test/Analysis/z3/crosscheck-statistics.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/crosscheck-statistics.c`
- `Purpose:` Verifies z3 crosscheck statistics counters.
- `Key symbols/config:` `accepting()` yields a real divide-by-zero report; `rejecting()` constructs an infeasible path that should be refuted.
- `Dependencies/integration:` Uses `-analyzer-stats` and `FileCheck` against `BugReporter` and `Z3CrosscheckOracle` counts.
- `Risks/study notes:` This is instrumentation validation, not semantic-path modeling.
