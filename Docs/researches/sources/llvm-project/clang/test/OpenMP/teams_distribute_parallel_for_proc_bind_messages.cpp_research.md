# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_proc_bind_messages.cpp

Source group: `group-005997-0c6284780c66`
Grouped report: `Docs/researches/groups/group-005997-0c6284780c66_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_proc_bind_messages.cpp`
Purpose: Parser/sema diagnostics test for `proc_bind(...)` on `teams distribute parallel for`, with OpenMP-version-sensitive expectations.

Important symbols/configuration: The file is duplicated across template (`tmain`) and non-template (`main`) contexts to ensure the same diagnostics appear both before and after template instantiation. `RUN:` lines define separate verify prefixes for default/OpenMP 5.1 (`expected,omp51`) and OpenMP 5.0 (`expected,omp50`). The accepted spellings differ by version: OpenMP 5.1 diagnostics mention `primary`, while 5.0 does not.

Dependencies: Clang verify mode, OpenMP version selection via `-fopenmp-version=50`, and parser/sema handling of combined directives. No IR is checked.

Integration role: Covers malformed clause syntax, empty argument lists, missing `)`, duplicated `proc_bind` clauses on one directive, invalid identifiers, and valid `master`/`spread` usage. The nested `#pragma omp parallel proc_bind(close)` preceding a target-teams-distribute-parallel-for with `proc_bind(spread)` checks that independent proc-bind clauses on different directives coexist.

Risks: This test is especially sensitive to exact diagnostic wording and version gating. It does not include a positive `primary` case, so it proves only the diagnostic surface for 5.1, not successful lowering/acceptance of that spelling.

Study notes: The file is mainly about grammar and versioned keyword sets. The repeated template/non-template blocks are deliberate; they guard against parser-only fixes that fail under template instantiation or vice versa.
