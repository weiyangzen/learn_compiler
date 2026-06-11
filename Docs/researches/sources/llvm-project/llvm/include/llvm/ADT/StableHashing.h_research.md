# Research: sources/llvm-project/llvm/include/llvm/ADT/StableHashing.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/StableHashing.h`
- Purpose: small API for “stable” 64-bit hashes intended to survive across processes/runs for a given compiler version.
- Important symbols: `using stable_hash = uint64_t`; `stable_hash_combine` hashes arrays of stable hashes with `xxh3_64bits`; fixed-arity overloads byte-swap inputs to little-endian before combining; `get_stable_name` strips LLVM-added suffix patterns; `stable_hash_name` hashes the normalized name.
- Dependencies/integration: uses `ArrayRef`, `StringRef`, endian helpers, and LLVM’s xxhash wrapper.
- Risks: comments explicitly say implementation may change with compiler improvements, so “stable” is version-relative, not a forever ABI guarantee; name normalization only handles the visible suffix conventions.
- Study notes: the endian swap is the critical portability detail; it makes combined hashes independent of host endianness.
