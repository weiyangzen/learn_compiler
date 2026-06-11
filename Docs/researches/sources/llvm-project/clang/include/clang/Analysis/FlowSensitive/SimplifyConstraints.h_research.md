# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/SimplifyConstraints.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/SimplifyConstraints.h`
- Purpose: SAT-preserving simplification of conjunctions of formulas.
- Important symbols/configuration: `SimplifyConstraintsInfo` records equivalent-atom classes and atoms proven true/false; `simplifyConstraints` rewrites a `SetVector<const Formula *>`.
- Dependencies/integration/risks/study notes: depends on `Arena` and formula sets; important nuance is satisfiability preservation, not solution-set preservation, so simplification is safe for feasibility queries but may lose model detail.
