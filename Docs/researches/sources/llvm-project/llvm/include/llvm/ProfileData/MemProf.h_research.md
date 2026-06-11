# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProf.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProf.h`
- Purpose: defines the in-memory and indexed MemProf data model, schema handling, serialization traits, and on-disk hash-table adapters.
- Important symbols: `IndexedVersion` (`Version2`..`Version4`); `Meta` enum generated from `MIBEntryDef.inc`; `PortableMemInfoBlock` for schema-aware partial serialization/deserialization; `Frame`; `IndexedAllocationInfo`; `IndexedMemProfRecord`; inline `MemProfRecord`; `getGUID`; on-disk traits `RecordLookupTrait`, `RecordWriterTrait`, `Frame*Trait`, `CallStack*Trait`; `LineLocation` and `CallEdgeTy`.
- Dependencies/config: depends on `MemProfData.inc` for raw runtime structs, `GlobalValue::GUID`, endian helpers, YAML hooks, and LLVM dense/small containers.
- Integration role: shared foundation for memprof readers, writers, summary builders, radix-tree encoding, and YAML conversion.
- Risks: schema-aware access uses assertions, so callers must only read/set fields present in `Schema`; symbol names in `Frame` are intentionally non-serialized and can diverge from GUID-only identity; versioned serialization paths must stay aligned with readers.
- Study notes: `PortableMemInfoBlock` is the key abstraction here; understand its schema bitset, then read `IndexedMemProfRecord::{serialize,deserialize,toMemProfRecord}` and the writer/lookup traits.
