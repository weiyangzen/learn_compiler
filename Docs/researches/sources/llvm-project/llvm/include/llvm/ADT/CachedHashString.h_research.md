# Research: sources/llvm-project/llvm/include/llvm/ADT/CachedHashString.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/CachedHashString.h`
Purpose: owning and non-owning string wrappers that cache a precomputed hash for fast `DenseMap`/`DenseSet` keys. Key pieces are `CachedHashStringRef`, `CachedHashString`, conversion to `StringRef`, custom `DenseMapInfo` specializations, and explicit handling of DenseMap empty/tombstone sentinels; it depends on `DenseMapInfo` and `StringRef` and integrates as a prehashed string key type. Risks/study notes: `CachedHashStringRef` is non-owning, owning strings are not null-terminated, hashes are trusted for fast reject but equality still checks bytes, and copyability exists mainly for container compatibility rather than ideal ownership semantics.
