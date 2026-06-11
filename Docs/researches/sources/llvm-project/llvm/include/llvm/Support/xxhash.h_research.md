# Research: sources/llvm-project/llvm/include/llvm/Support/xxhash.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/xxhash.h`
Declaration-only wrapper for xxHash XXH3 entry points. It exposes `xxh3_64bits`, a native-layout `XXH128_hash_t` with equality operator, and `xxh3_128bits`; inline overloads for `ArrayRef`/`StringRef` are intentionally elsewhere. Integration role is fast non-cryptographic hashing in LLVM APIs; study note: layout/endian comment on `XXH128_hash_t` matters for serialization/comparison code.
