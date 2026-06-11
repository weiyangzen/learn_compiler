# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/CNFFormula.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/CNFFormula.cpp`
- Purpose: converts symbolic boolean `Formula` graphs into CNF with bounded clause size and lightweight preprocessing.
- Important symbols: `CNFFormulaBuilder` tracks unit clauses and simplifies/elides literals while building; `CNFFormula` stores clauses via flat `Clauses` plus `ClauseStarts`; `buildCNF()` assigns variables to subformulas, emits Tseitin-style constraints for each operator kind, and performs a final unit-clause simplification pass.
- Dependencies and integration: depends on `CNFFormula.h`, `Formula`, dense maps/sets, and queues; forms the SAT-facing representation used by solvers in the flow-sensitive subsystem.
- Behavioral details: top-level formulas are asserted true via unit clauses; each operator kind (`And`, `Or`, `Not`, `Implies`, `Equal`) has explicit CNF encodings; repeated subformulas share variables.
- Risks: preprocessing is intentionally incomplete and only catches contradictions implied by observed unit clauses; clause simplification assumes small clauses and distinct literals; correctness relies on the operator encodings and variable map consistency.
- Study notes: this is classic linear-size Tseitin conversion with some local simplification; reading the per-operator encodings is the key to validating solver behavior.
