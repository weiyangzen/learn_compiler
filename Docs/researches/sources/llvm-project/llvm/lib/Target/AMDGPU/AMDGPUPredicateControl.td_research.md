# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPredicateControl.td

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPredicateControl.td`
Purpose: TableGen utility record for assembling predicate lists controlling AMDGPU instruction availability.

Important symbols/configuration:
- `TruePredicate` and `FalsePredicate`.
- `True16PredicateClass` / `NoTrue16Predicate` distinguish “true16” predicates from generic always-true predicates.
- `PredicateControl` record aggregates `SubtargetPredicate`, `AssemblerPredicate`, `WaveSizePredicate`, `True16Predicate`, and `OtherPredicates`.
- `Predicates` list is built by folding and removing default no-op predicates.

Dependencies/integration:
- Consumed by TableGen instruction definitions elsewhere in the AMDGPU backend.

Risks:
- The comment notes a TableGen limitation; the custom `True16PredicateClass` is a workaround, so misuse of plain predicates where true16 is expected could bypass intended structure.
- Predicate ordering/removal logic is macro-like and easy to misunderstand.

Study notes:
- The `!foldl` expression is the key: it canonicalizes the final predicate list by dropping `TruePredicate` and `NoTrue16Predicate`.
