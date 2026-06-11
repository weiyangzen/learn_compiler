# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStream.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStream.h`
Reader for TPI/IPI streams. Important state is the `TpiStreamHeader`, `CVTypeArray`, `LazyRandomTypeCollection`, type-record substream, optional hash stream data (`HashValues`, `TypeIndexOffsets`, `HashAdjusters`, `HashMap`), and query APIs like `findFullDeclForForwardRef`, `findRecordsByName`, `getType*`, and `supportsTypeLookup()`. Dependencies include `PDBFile`, CodeView types, binary substreams, and raw TPI constants. Integration-wise this is the type backbone for the native symbol cache. Risk/study note: type lookup can be unavailable or partially populated depending on hash-stream presence and validity.
