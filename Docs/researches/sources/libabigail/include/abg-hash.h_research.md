# Research: sources/libabigail/include/abg-hash.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-hash.h`
- Purpose: declares hashing state management and hash functors for IR nodes and substructures.
- Important symbols:
  - `enum hashing_state`: tracks incremental/cyclic/subtype hashing phases.
  - Utility functions: `deserialize_hash`, `serialize_hash`, `combine_hashes`, `fnv_hash`, `hash(...)`.
  - Per-node hashing-state accessors: `get_hashing_state`, `set_hashing_state`, recursion markers.
  - Nested hasher structs for `decl_base`, `type_base`, `type_decl`, `qualified_type_def`, `pointer_type_def`, `reference_type_def`, `ptr_to_mbr_type`, `array_type_def`, `enum_type_decl`, `typedef_decl`, `function_type`, `method_type`, `member_base`, `class_or_union`, `class_decl`, `union_decl`.
- Dependencies: `abg-ir.h`, integer/string headers.
- Integration role: enables memoized structural hashing of ABI IR, likely for canonicalization, lookup, and diff acceleration.
- Risks:
  - Hashing API is tightly coupled to mutable per-node hashing state; misuse can produce stale or partial cached hashes.
  - Cycle handling is explicit and nontrivial; recursive type graphs are a correctness hotspot.
- Study notes: read alongside `type_or_decl_base::hash_value()` declarations in `abg-ir.h` to understand where caching hooks in.
