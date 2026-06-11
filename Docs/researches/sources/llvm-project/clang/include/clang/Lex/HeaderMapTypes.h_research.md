# Research: sources/llvm-project/clang/include/clang/Lex/HeaderMapTypes.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/HeaderMapTypes.h`
- Purpose: defines the on-disk binary layout constants and structs for header map files.
- Key symbols: `HMAP_HeaderMagicNumber`, `HMAP_HeaderVersion`, `HMAP_EmptyBucketKey`, plus POD structs `HMapBucket` and `HMapHeader`.
- Integration role: low-level ABI contract consumed by `HeaderMapImpl`; comments document bucket array followed by string pool at `StringsOffset`.
- Dependencies: standalone except for `<cstdint>`, making it safe for binary-format code and serialization helpers.
- Risks/study notes: this is binary-tooling relevant: field sizes/order are format-defining, so changes are ABI-breaking for existing `.hmap` files.
