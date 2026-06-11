# Research: sources/libabigail/include/abg-interned-str.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-interned-str.h`
- Purpose: interned string facility used across libabigail for fast identity/equality and reduced string duplication.
- Important symbols:
  - `interned_string`: lightweight wrapper over `std::string*` with pointer-identity equality for interned-to-interned comparisons.
  - Conversion and comparison operators against `std::string`.
  - `hash_interned_string`: hashes underlying pointer value.
  - `interned_string_pool`: owns distinct strings and creates `interned_string` handles.
- Dependencies: STL strings, hashing, unordered containers.
- Integration role: foundational performance primitive used throughout IR naming/maps (`interned_string` appears heavily in `abg-ir.h` and `abg-fwd.h`).
- Risks:
  - Value semantics depend on pool lifetime; pointer-backed handles become invalid if pool ownership is mishandled.
  - `operator string()` materializes copies, so careless conversion can defeat interning benefits.
  - Lexicographic `<` converts to strings and is not O(1).
- Study notes: the design intentionally keeps `interned_string` pointer-sized; most map/set APIs in the IR use it as a canonical key type.
