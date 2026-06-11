# Research: sources/libabigail/src/abg-ir-priv.h

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-ir-priv.h`
- Purpose: major private IR infrastructure header. It exposes internal types, caches, hashing/canonicalization helpers, ordering functors, and private storage for core IR objects.
- Important symbols/configuration:
  - Comparison/canonicalization primitives: `comparison_result`, `real_type`, `parse_real_type`.
  - Private object state: `translation_unit::priv`, `type_or_decl_base::priv`, `type_base::priv`, `environment::priv`, `class_or_union::priv`, `function_type::priv`.
  - Hash/canonicalization helpers: `do_hash_value`, `set_or_get_cached_hash_value`, `sort_types_for_hash_computing_and_c14n`, `canonicalize_types`, `hash_and_canonicalize_types`, `sort_and_canonicalize_types`.
  - Ordering utilities: `decl_topo_comp`, `type_topo_comp`, `sort_for_hash_functor`.
  - Performance-oriented internals:
    - “poor man’s RTTI” in `type_or_decl_base::priv` via `kind_`, `rtti_`, and cached base-subobject pointers.
    - Raw-address comparison caches in `environment::priv`.
    - Canonical-type indexing and naked canonical-type pointers in `type_base::priv`.
    - Multiple debug-only code paths guarded by `WITH_DEBUG_SELF_COMPARISON` and `WITH_DEBUG_TYPE_CANONICALIZATION`.
- Dependencies: `abg-hash.h`, `abg-corpus.h`, `abg-tools-utils.h`, and broad IR types from surrounding headers.
- Integration role: this is the hidden machinery behind IR equality, hashing, canonicalization, topo ordering, and debug validation. Many performance-sensitive behaviors are defined here rather than in the public IR interfaces.
- Risks:
  - Heavy reliance on mutable internal state and raw-pointer identity makes the machinery nontrivial to reason about and likely not thread-safe.
  - Comparison caches are keyed by object addresses, so correctness depends on object lifetime and immobility.
  - Push/pop stacks in `environment::priv` for composite-type comparisons require strict symmetry; early exits would be hazardous.
  - `set_hash_value` only accepts some hashing states, so subtle state bugs can silently prevent caching.
- Study notes: if you need to understand why type comparison is fast, start here. The main themes are canonicalization, cached hashes, topo sorting for deterministic processing, and replacing expensive RTTI with manual tagging.
