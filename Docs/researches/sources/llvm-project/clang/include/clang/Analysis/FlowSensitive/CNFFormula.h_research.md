# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/CNFFormula.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/CNFFormula.h`
- Purpose: defines a compact 3-CNF representation used by SAT-related logic.
- Important symbols/configuration: `Variable`, `Literal`, `ClauseID` encodings; helpers like `posLit`, `negLit`, `notLit`, `var`; `CNFFormula` stores flat literal arrays plus clause-start offsets and exposes mutable clause-iteration; `buildCNF` converts `Formula` trees and returns atom-variable mapping.
- Dependencies/integration/risks/study notes: depends on `Formula.h` and LLVM arrays/maps; integration role is solver input normalization; pay attention to sentinel/null encodings and the early `KnownContradictory` optimization for unit-clause conflicts.
