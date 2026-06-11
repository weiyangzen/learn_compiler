# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/Hash.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/Hash.cpp`
Purpose: implements legacy PDB hash functions used across name tables, TPI/IPI, and buffer checksums. Important symbols: `hashStringV1`, `hashStringV2`, `hashBufferV8`. Dependencies/integration: uses endian helpers and `JamCRC`; these hashes feed GSI/global lookup and other native PDB structures. Risks/study notes: functions reinterpret raw string bytes as little-endian integers, so exact byte layout is the ABI; any change here is format-breaking.
