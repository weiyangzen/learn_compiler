# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordMapping.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/SymbolRecordMapping.cpp`
- Purpose: authoritative symbol-field serialization/deserialization map between concrete symbol record structs and on-wire CodeView layout.
- Important symbols: `visitSymbolBegin/End` bound record size and align to container rules; each `visitKnownRecord` maps fields in exact serialized order using `CodeViewRecordIO` helpers (`mapInteger`, `mapEnum`, `mapStringZ`, `mapVectorTail`, `mapByteVectorTail`, etc.). `decodeFramePtrReg` and `encodeFramePtrReg` translate compact frame-pointer encodings to `RegisterId` for x86/x64.
- Dependencies / integration / risks: this file is central ABI knowledge for symbol records. It includes reserved/padding fields that must stay byte-accurate. ARM/AArch64 frame-pointer encoding is still marked FIXME, so non-x86/x64 support is incomplete in these helpers.
