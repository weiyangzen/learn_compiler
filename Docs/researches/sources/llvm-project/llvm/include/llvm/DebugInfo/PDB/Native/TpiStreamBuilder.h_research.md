# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStreamBuilder.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStreamBuilder.h`
Writer for TPI/IPI streams. Important data are accumulated type-record buffers/hashes/index offsets, chosen `VerHeader`, and the allocated hash-stream index; public methods add records, finalize layout, compute serialized length, and commit to an MSF buffer. Dependencies are MSF builder/layout classes, binary stream refs, and CodeView type records. Integration-wise this is the emission counterpart to `TpiStream`. Risk/study note: record counts, byte sizes, and index-offset tables must stay synchronized exactly.
