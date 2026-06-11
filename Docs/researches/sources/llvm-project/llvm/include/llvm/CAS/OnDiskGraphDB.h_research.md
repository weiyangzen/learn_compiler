# Research: sources/llvm-project/llvm/include/llvm/CAS/OnDiskGraphDB.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/OnDiskGraphDB.h`
- Purpose: main on-disk CAS graph/object database independent of the hash algorithm, storing object payloads and references keyed by fixed-size digests.
- Important symbols: compact reference types `InternalRef`, `InternalRef4B`, `InternalRefArrayRef`; external API types `ObjectID`, `ObjectHandle`; core methods `store`, `storeFile`, `load`, `getReference`, `getExistingReference`, `containsObject`, `getObjectData`, `validate`, `open`; upstream fault-in policy via `FaultInPolicy`.
- Dependencies/integration: layered over `OnDiskTrieRawHashMap` for hash-to-record indexing and `OnDiskDataAllocator` for packed storage; optionally participates in upstream/primary cache hierarchy and logger instrumentation.
- Risks/study notes: offset-size optimization (`InternalRef4B`) means format depends on storage scale; upstream fault-in can import single nodes or full trees and is recorded as persistent policy; comments call out crash windows around storage size accounting and file-backed leaf optimizations.
