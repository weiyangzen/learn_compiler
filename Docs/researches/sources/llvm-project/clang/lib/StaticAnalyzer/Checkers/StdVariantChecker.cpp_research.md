# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StdVariantChecker.cpp

Source group: `group-004997-c47f0627832e`
Grouped report: `Docs/researches/groups/group-004997-c47f0627832e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StdVariantChecker.cpp`
- Purpose: track the currently held alternative type of `std::variant` and report invalid `std::get` calls when the requested type/index does not match the stored one.
- Core symbols:
  - `REGISTER_MAP_WITH_PROGRAMSTATE(VariantHeldTypeMap, const MemRegion *, QualType)` stores per-region held type.
  - Namespace helpers detect copy/move ctor/assignment calls and identify `std::variant`.
  - `StdVariantChecker` uses `CallDescription`s for variant constructors, assignment, and `std::get`.
- Main behavior:
  - `evalCall` ignores system-header-originated calls, then:
    - handles `std::get`,
    - handles `std::variant` constructors/assignment.
  - Default construction is special-cased: `handleDefaultConstructor` stores template argument `0` as the active type.
  - Non-default construction/assignment delegates to `handleConstructorAndAssignment<VariantHeldTypeMap>` from `TaggedUnionModeling.h`.
  - `checkRegionChanges` removes stale state with `removeInformationStoredForDeadInstances`.
- `std::get` handling:
  - Confirms argument is a `std::variant`.
  - Looks up stored active type from program state.
  - Extracts requested type either directly from `std::get<T>` or indirectly from `std::get<I>` by resolving the `I`th variant template argument.
  - Compares canonical types; on mismatch emits `BadVariantType`.
- Visible dependencies:
  - `TaggedUnionModeling.h` supplies shared tagged-union modeling utilities.
  - Static Analyzer call modeling, program state, bug reporting.
  - AST template/type APIs for alias-unwrapping and template argument inspection.
- Integration role:
  - Specialized checker layered on generic tagged-union support, giving the analyzer concrete knowledge about `std::variant` state across object lifetime operations.
- Risks and limits visible in code:
  - Only default constructor and single-argument constructor/assignment paths are handled here; multi-argument construction is explicitly unmodeled.
  - If region/type/template info is unavailable, the checker silently gives up rather than approximating.
  - `std::get` diagnostics depend on having tracked region-backed state; temporary or opaque flows may be missed.
  - No visible modeling here for exceptional states such as `valueless_by_exception`.
- Study notes:
  - The checker is small because most mutation logic is delegated to `TaggedUnionModeling.h`.
  - Alias-unwrapping in `getTemplateArgsFromVariant` matters for `using` aliases of `std::variant`.
  - The bug text is built from stored vs requested type names, with a small article helper for readability.
