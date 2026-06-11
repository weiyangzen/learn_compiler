# Research: sources/llvm-project/clang/test/Analysis/malloc-annotations.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-annotations.c`
- Purpose: exercises ownership attributes (`ownership_returns/takes/holds`) and their interaction with `unix.Malloc`, leak/use-after-free detection, and attribute combinations.
- Key configuration: optimistic dynamic memory modeling, plus `core`, `unix.Malloc`, unreachable-code, and expr-inspection checkers.
- Important symbols: `my_malloc`, `my_free`, `my_hold`, `my_hold2`, user-defined ownership pools, GH183344 regression APIs, and many `af*` / `testGH183344_*` cases.
- Dependencies: Clang ownership attributes drive the checker instead of hardcoded API names.
- Integration role: validates custom API contracts, non-owned transitions, multiple-argument consumption, and no-crash handling for mixed return/take annotations.
- Risks/study notes: this file mixes active semantics with crash regressions; several cases intentionally model “held” memory as no longer owned by the caller.
