# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiHashing.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiHashing.cpp`
- Implements PDB/TPI type hashing rules for tag records and general type records.
- Notable logic: anonymous/forward/scoped UDT hashing diverges between name-based hashing and full-record `hashBufferV8`; source-line records hash on embedded UDT index; all other records fall back to CRC32 (`JamCRC`).
- Integration is with `TpiStream::findFullDeclForForwardRef()` and writer-side hash generation. Study note: the code mirrors Microsoft-ish semantics closely, especially for forward refs vs full declarations.
