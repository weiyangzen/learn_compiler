# Research: sources/llvm-project/clang/lib/AST/Linkage.h

Source group: `group-004833-aaee85bf1978`
Grouped report: `Docs/researches/groups/group-004833-aaee85bf1978_research.md`

## `sources/llvm-project/clang/lib/AST/Linkage.h`
- Purpose: internal AST utility declarations for computing `LinkageInfo` and visibility for declarations, types, template arguments, and values.
- Important symbols:
  - `LVComputationKind` is a compact policy object controlling whether visibility is computed for types vs values, whether explicit visibility attrs are ignored, and whether all visibility is ignored.
  - `LVComputationKind::forLinkageOnly()` configures a linkage-only query by suppressing all visibility effects.
  - `LinkageComputer` owns the computation API and a memoization cache.
  - Public entry points: `computeLVForDecl`, `getLVForDecl`, `computeTypeLinkageInfo`, `getDeclLinkageAndVisibility`, `getTypeLinkageAndVisibility`.
  - Private helpers break the problem down by namespace-scope decls, class members, closures, locals, types, template parameter lists, template argument lists, and `APValue`s.
- Configuration/data dependencies:
  - Depends on AST declaration/type classes and `LinkageInfo`.
  - Caching key is `llvm::PointerIntPair<const NamedDecl *, 3>` where the integer encodes `LVComputationKind`.
  - Uses `std::optional` for cache lookup misses.
- Integration role:
  - Centralizes the rule-heavy linkage/visibility algorithm behind a reusable object instead of recomputing recursively at every call site.
  - The cache specifically targets template-heavy recursive patterns that would otherwise cause exponential behavior.
  - The split between `compute*` and `get*` suggests “raw calculation” vs “cached/retrieved canonical query” usage.
- Risks/edge cases:
  - Cache correctness depends on `LVComputationKind::toBits()` uniquely encoding all policy choices.
  - Because the cache key is `NamedDecl*`, callers must use canonical/appropriate decl identities consistently.
  - Visibility rules differ for type vs value contexts; using the wrong `ExplicitVisibilityKind` would silently skew results.
- Study notes:
  - This header is the map of the linkage subsystem, not the rules themselves.
  - The private helper list is a good outline of the language features that materially affect linkage/visibility in Clang.
