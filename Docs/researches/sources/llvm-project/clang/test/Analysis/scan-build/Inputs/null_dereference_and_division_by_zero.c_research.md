# Research: sources/llvm-project/clang/test/Analysis/scan-build/Inputs/null_dereference_and_division_by_zero.c

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/Inputs/null_dereference_and_division_by_zero.c`
Purpose: scan-build input with two distinct bug kinds on disjoint branches. It checks report generation when one function can emit either null dereference or division by zero depending on path.

Important symbols/configuration: `if (x)` branch dereferences `p = 0`; `else` branch does `1 / x` with `x == 0`. Both are intentional and mutually exclusive.

Dependencies/integration role: likely used for scan-build reporting/counting and category handling. It provides a compact multi-bug TU.

Risks/study notes: useful to verify path-specific report emission rather than deduplication.
