# Research: sources/libabigail/src/abg-hash.cc

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-hash.cc`
- Purpose: implements stable hashing utilities plus a large portion of IR-node hash functors used for type canonicalization, equality shortcuts, and reproducible output.
- Important symbols/configuration:
  - Serialization helpers for XXH64 hashes: `deserialize_hash`, `serialize_hash`.
  - Primitive hash combinators: `combine_hashes`, `hash(uint64_t, seed)`, `hash(const string&)`, `fnv_hash`.
  - IR state helpers: `get_hashing_state`, `set_hashing_state`, `is_recursive_artefact`.
  - Cycle-handling macros: `MAYBE_RETURN_EARLY_FROM_HASHING_TO_AVOID_CYCLES`, `MAYBE_FLAG_TYPE_AS_RECURSIVE`, `MAYBE_RETURN_EARLY_IF_HASH_EXISTS`.
  - Hash functors shown here cover many IR nodes: `type_base`, `decl_base`, `type_decl`, `typedef_decl`, `qualified_type_def`, pointer/reference/array/member-pointer types, enums, function/method types, class/union hierarchies, and base specs.
- Dependencies: `xxhash.h`, `abg-ir-priv.h`, `abg-ir.h`, plus the private IR helper APIs used to traverse underlying types and cache results.
- Integration role: core performance mechanism for canonicalization and type comparison. Hashes let libabigail cheaply short-circuit many structural equality cases.
- Risks:
  - `char_to_int` accepts any alphabetic character `a-z`/`A-Z`, not just `a-f`/`A-F`, so malformed hexadecimal strings can be “accepted” into invalid values.
  - `deserialize_hash` does not validate input length or characters beyond debug assertions.
  - Recursive/cycled types can yield empty hashes intentionally, which pushes work back to structural comparison and makes caching behavior subtle.
  - Many functors manipulate hashing-state transitions directly; correctness depends on the surrounding `set_or_get_cached_hash_value` discipline from private IR code.
- Study notes: the interesting part is not the hash algorithm choice alone, but the cycle protocol. Hashing state is used as a graph-traversal guard to keep recursive IR types tractable.
