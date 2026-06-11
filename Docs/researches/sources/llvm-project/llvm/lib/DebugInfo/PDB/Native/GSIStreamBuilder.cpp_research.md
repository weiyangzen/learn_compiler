# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GSIStreamBuilder.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GSIStreamBuilder.cpp`
Purpose: builds global/public symbol index streams and the shared symbol-record stream for native PDB writing. Important symbols: `GSIHashStreamBuilder`, `BulkPublic` serialization, bucket finalization, `addPublicSymbols`, `addGlobalSymbol`, `finalizeMsfLayout`, `commit*Stream` methods, and `computeAddrMap`. Dependencies/integration: uses CodeView symbol serialization/name extraction, MSF stream allocation, PDB hash algorithms, parallel sort/hash assignment, and on-disk GSI structures. Risks/study notes: record ordering and bucket sorting intentionally mirror Microsoft PDB behavior, including case-insensitive ASCII comparison and stable tie-breaking by symbol offset; duplicate suppression is limited to some symbol kinds (`S_UDT`, `S_CONSTANT`).
