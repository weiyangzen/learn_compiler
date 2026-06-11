# Research: sources/llvm-project/llvm/lib/ProfileData/DataAccessProf.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/DataAccessProf.cpp`
Purpose: stores, canonicalizes, serializes, and deserializes data-access profile records used by MemProf v4, keyed by canonical symbol names or string-literal hashes.

- Important symbols: `saveStringToMap` interns strings with stable indices; `getCanonicalName` normalizes symbol names through `InstrProfSymtab::getCanonicalName`; `DataAccessProfData::setDataAccessProfile`, `getProfileRecord`, `isKnownColdSymbol`, and `addKnownSymbolWithoutSamples` are the main mutators/query APIs.
- Serialization layout: `serializeSymbolsAndFilenames` writes sampled-symbol strings plus known-cold symbols as one compressed string blob; `serialize` then writes cold hash set, record count, per-record symbol ID / literal flag / access count / source locations.
- Deserialization: `deserialize`, `deserializeSymbolsAndFilenames`, and `deserializeRecords` rebuild interned strings, cold-symbol sets, cold-hash sets, and profile records from little-endian fields.
- Dependencies/integration: tied to MemProf and InstrProf utilities, especially name canonicalization and compressed-string helpers; `IndexedMemProfData.cpp` is the visible consumer for v4 payload embedding.
- Risks/study notes: duplicate symbols are rejected instead of aggregated, so callers must pre-merge counts; `getProfileRecord` suppresses canonicalization failure for empty names; deserialization assumes encoded IDs index into the reconstructed string vector correctly, with little defensive validation at the location-record level.
