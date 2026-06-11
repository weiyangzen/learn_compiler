# Research: sources/llvm-project/llvm/include/llvm/TableGen/SetTheory.h

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/SetTheory.h`
- Purpose: evaluates DAG expressions into ordered sets of `Record*`, with support for both built-in set operators and target-specific set expanders.
- Important symbols:
  - `SetTheory::RecSet` is `SmallSetVector<const Record *, 16>`, preserving insertion order while deduplicating.
  - `Operator` is the pluggable DAG-op interface; `apply` mutates a result set.
  - `Expander` is the pluggable named-set expansion interface for records representing sets.
  - `Expansions` memoizes expanded record sets; `Operators` and `Expanders` are name-indexed registries.
  - Public API: `addExpander`, `addFieldExpander`, `addOperator`, `evaluate`, `expand`.
- Dependencies/configuration: depends on `Init`, `DagInit`, `Record`, `SMLoc`, and LLVM container types (`SetVector`, `StringMap`).
- Integration role: used by TableGen backends that need to interpret `.td` DAGs as ordered record sets, especially instruction/register set descriptions.
- Risks:
  - Ordering matters because `RecSet` is ordered; changing evaluation order can change output even when the mathematical set is identical.
  - Expansion is memoized by `Record*`; mutable records or late resolution would interact poorly if used after caching.
  - Error handling and operator semantics are not visible here; consumers must inspect implementation for diagnostics and recursion behavior.
- Study notes: distinguish two concepts: “operator evaluation” for DAG syntax and “record expansion” for named sets. `addFieldExpander` is the convenience path for classes whose set contents live in one field.
