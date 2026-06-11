# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeRecordHelpers.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeRecordHelpers.cpp`
- Purpose: small utility layer for common record queries: forward-ref detection, modifier target lookup, and size estimation.
- Important symbols: `isUdtForwardRef` deserializes class/enum/union records and tests `ClassOptions::ForwardReference`; `getModifiedType` extracts the sole referenced type from an `LF_MODIFIER`; `getSizeInBytesForTypeIndex` covers simple-type and simple-pointer widths; `getSizeInBytesForTypeRecord` returns UDT declared size for classes/unions and raw record length otherwise.
- Dependencies / integration / risks: depends on `TypeDeserializer` and `TypeIndexDiscovery`. Size computation for non-simple/non-UDT records is intentionally approximate (`CVT.length()`), so callers should not treat it as a complete language-level object-size oracle.
