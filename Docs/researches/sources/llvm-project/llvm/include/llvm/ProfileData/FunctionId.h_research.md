# Research: sources/llvm-project/llvm/include/llvm/ProfileData/FunctionId.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/FunctionId.h`

- Purpose: defines a compact sample-profile function identifier that can represent either a string name or a precomputed 64-bit MD5 hash.
- Important symbols/config:
  - `sampleprof::FunctionId` with dual representation: `Data != nullptr` means string, otherwise `LengthOrHashCode` is hash.
  - Core operations: `equals`, `compare`, `str`, `stringRef`, `getHashCode`, `isStringRef`, `empty`.
  - LLVM/STL map support: `DenseMapInfo<FunctionId>` and `std::hash<FunctionId>`.
- Dependencies: uses `MD5`, `StringRef`, hashing helpers, raw streams.
- Integration role: avoids forced string materialization when reading binary/extbinary sample profiles that already store hashed function identities.
- Risks:
  - A hash-form `FunctionId` is intentionally never equal to a string-form `FunctionId` even if the hash corresponds to that string.
  - `stringRef()` asserts if called on a hash-form object.
  - Empty/tombstone sentinel handling matters because `DenseMapInfo` reserves special hash values.
- Study notes: compare semantics are total-ordering-friendly but not identity-recovering; treat this as an opaque key type, not a universal name wrapper.
