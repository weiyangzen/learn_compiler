# Research: sources/llvm-project/llvm/lib/IR/Assumptions.cpp

Source group: `group-006343-58a313911c66`
Grouped report: `Docs/researches/groups/group-006343-58a313911c66_research.md`

## `sources/llvm-project/llvm/lib/IR/Assumptions.cpp`

- **Purpose:** Provides helpers for reading and mutating assumption strings encoded in the function attribute keyed by `AssumptionAttrKey`.
- **Important symbols/configuration:** Internal helpers `hasAssumption(const Attribute&, ...)`, `getAssumptions(const Attribute&)`, and templated `addAssumptionsImpl()` back public overloads for `Function` and `CallBase`. `getKnownAssumptionStrings()` returns a process-global `StringSet<>` of recognized assumption names, currently centered on OpenMP/OpenMPOpt-related strings.
- **Dependencies:** Uses LLVM attribute APIs, `Function`, `CallBase`, `StringExtras::join`, `SetOperations::set_union`, and `DenseSet<StringRef>`.
- **Integration role:** This is a thin utility layer between IR attributes and passes that want semantic assumption tags on functions or calls. `CallBase` lookup is two-level: it first checks the callee `Function` when directly known, then the callsite function attribute itself.
- **Risks:** Assumptions are stored as comma-separated strings without escaping, so commas are structural. `addAssumptionsImpl()` rebuilds the attribute from a `DenseSet`, which does not guarantee deterministic iteration order; serialized attribute value ordering may vary and can create test churn. `StringRef` entries in returned sets reference existing attribute storage rather than owning copies.
- **Study notes:** The code is intentionally minimal: assumptions are just string membership, not typed metadata. Distinguish `hasAssumption(CallBase, ...)` from `getAssumptions(CallBase)`: the former consults the direct callee function too, while the latter only reads the callsite attribute.
