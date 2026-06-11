# Research: sources/llvm-project/llvm/include/llvm/ProfileData/HashKeyMap.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/HashKeyMap.h`

- Purpose: generic wrapper that replaces an associative container’s original key with `hash_value(KeyT)` to save memory and speed lookups.
- Important symbols/config:
  - Template `HashKeyMap<MapT, KeyT, ValueT, ...>` deriving from `MapT<hashed-key, ValueT, ...>`.
  - Key APIs: `try_emplace`, `operator[]`, `find`, `lookup`, `count`, `erase`.
  - Requires `llvm::hash_value(KeyT)` support.
- Dependencies: only hashing utilities and the chosen underlying map template.
- Integration role: used where hash-collision risk is acceptable and preserving the original key is unnecessary or moved into the mapped value.
- Risks:
  - Hash collisions are silently treated as key equivalence; this is explicitly not safe for correctness-critical data structures.
  - The original key is not stored unless the mapped type does so itself.
- Study notes: header comment gives the intended use case clearly: profile-loading/performance-sensitive scenarios where occasional collision is tolerable.
