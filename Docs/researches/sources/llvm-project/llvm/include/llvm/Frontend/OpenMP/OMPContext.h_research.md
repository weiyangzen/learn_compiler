# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPContext.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPContext.h`
- Purpose: APIs and data structures for OpenMP context traits used by `declare variant` and `metadirective` matching.
- Important symbols:
  - Macro-generated enums from `OMPKinds.def`: `TraitSet`, `TraitSelector`, `TraitProperty`.
  - String/lookup APIs: `getOpenMPContextTraitSetKind`, `...SelectorKind`, `...PropertyKind`, name/listing helpers, and trait-validation helpers.
  - `VariantMatchInfo` stores required traits, ISA raw strings, construct nesting order, and optional trait scores.
  - `OMPContext` stores active traits for a source location plus construct nesting order; constructor takes device-compilation and target triple context.
  - Matching APIs:
    - `isVariantApplicableInContext`
    - `getBestVariantMatchForContext`
  - `DenseMapInfo<omp::TraitProperty>` specialization supports dense maps keyed by trait properties.
- Dependencies:
  - Uses `OMPConstants.h`, `APInt`, `BitVector`, `DenseMap`, and `Triple`.
  - Trait inventories/names are generated from `OMPKinds.def`.
- Integration role:
  - Semantic backbone for OpenMP context-based dispatch/selection.
  - Encodes both presence-based matching and score-based ranking of variants.
  - Explicitly preserves ordered construct nesting via `ConstructTraits`, not just set membership.
- Risks:
  - Trait matching has both enum-based and raw-string ISA-based paths; ISA correctness depends on target-specific `matchesISATrait`.
  - Ordered construct traits imply callers must add traits in exact nesting order.
  - `DeviceOrImplementationSetOnly` adds a partial-evaluation mode that can be misused if callers expect full applicability.
- Study notes:
  - `VariantMatchInfo::addTrait` is the key mutation path; watch the special handling for `device_isa___ANY` and `target_device_isa___ANY`.
  - This header defines the model; actual matching policy lives in out-of-line implementations.
