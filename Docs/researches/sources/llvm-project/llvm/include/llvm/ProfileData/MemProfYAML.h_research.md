# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfYAML.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfYAML.h`
- Purpose: YAML schema and trait definitions for serializing/deserializing MemProf records, frames, GUIDs, portable MIBs, and data-access profiles.
- Important symbols: `GUIDHex64` strong typedef with hex-or-function-name parsing; `GUIDMemProfRecordPair`; `YamlDataAccessProfData`; top-level `AllMemProfData`; YAML `MappingTraits` for `Frame`, `PortableMemInfoBlock`, `AllocationInfo`, `CallSiteInfo`, `DataAccessProfRecord`, and sequences.
- Dependencies/config: uses `YAMLTraits`, `Format`, `DataAccessProf.h`, `MemProf.h`; deserialization accepts function names where GUID hex is normally expected by calling `memprof::getGUID`.
- Integration role: enables YAML-based tests, text interchange, and `YAMLMemProfReader`.
- Risks: `PortableMemInfoBlock` trait reaches into private state (`Schema`, field members) as a friend, so schema maintenance must stay synchronized; YAML input allows both hash and symbol forms, which can hide ambiguity if names hash unexpectedly.
- Study notes: the normalization helper classes for `Frame` and `CallSiteInfo` are the critical pieces that adapt GUID presentation without changing core structs.
