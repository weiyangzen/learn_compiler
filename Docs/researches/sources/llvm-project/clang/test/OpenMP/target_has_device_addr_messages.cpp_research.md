# Research: sources/llvm-project/clang/test/OpenMP/target_has_device_addr_messages.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_has_device_addr_messages.cpp`
- Purpose: parser and semantic diagnostics for `target has_device_addr`, including clause syntax, allowed operand categories, and conflicts with mapping/data-sharing clauses.
- Important symbols/configuration: `SA::func`, template `tfoo`, and `foo` cover good cases (`i`, `j`, `k`, arrays, aggregates, const data) and bad cases such as undeclared identifiers, incomplete syntax, `map(ps)` with `has_device_addr(ps)`, `firstprivate/private` conflicts, and invalid/infer-unable sections like `ps[:]` or unknown-bound arrays.
- Dependencies: `-verify`, `-ferror-limit 200`, `-Wuninitialized`, OpenMP default version and OpenMP 6.0, under both full and simd modes.
- Integration role: Sema regression suite for the clause’s legality matrix, especially duplicate data-environment markings.
- Risks/study notes: the tests treat aggregates like `S4`, `S5`, and `S6 h[10]` as accepted operands; the main failure modes are not type category but conflicting mapping ownership and section-shape inference.
