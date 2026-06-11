# Research: sources/libabigail/src/abg-comparison-priv.h

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/src/abg-comparison-priv.h`
- Purpose: internal private header for the comparison subsystem. It defines pimpl layouts, hashing/equality helpers, sorting/comparison functors, and private utility declarations used across libabigail internals but not intended for public clients.
- Important symbols/configuration: `types_or_decls_hash/equal`, `diff_hash/equal`, `diff_context::priv`, `diff::priv`, and many per-diff `priv` structs (`var_diff::priv`, `class_or_union_diff::priv`, `function_type_diff::priv`, `corpus_diff::priv`, etc.). `diff_context::priv` carries reporting/filtering/suppression flags; `diff::priv::is_filtered_out` centralizes category-based suppression logic.
- Dependencies/integration: includes `abg-hash.h`, `abg-suppression.h`, `abg-comparison.h`, `abg-comp-filter.h`, `abg-sptr-utils.h`, `abg-tools-utils.h`. It is the shared internal state model behind diff creation, canonicalization, lookup-table caching, suppression application, reporting order, and statistics emission.
- Risks/study notes: equality and hashing of diffs are pointer-identity based through `canonical_diff`, so lifecycle/invariant bugs can corrupt set/map behavior. The header exposes many mutable caches and counters across translation units, which makes ordering and invalidation rules important. If new `diff_category` bits or new diff subtypes are added, both the pimpl state and `is_filtered_out`/sort helper ecosystem need coordinated updates.
