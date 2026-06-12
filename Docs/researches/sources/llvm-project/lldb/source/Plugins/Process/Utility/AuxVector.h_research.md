# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/AuxVector.h

## Purpose
`AuxVector.h` declares the `AuxVector` helper for representing ELF auxiliary vectors in LLDB. It gives process plugins a small API for parsing, querying, and logging auxv records.

## Important APIs/data structures
The central type is `class AuxVector`. Its `EntryType` enum defines Linux and FreeBSD auxv keys including `AUXV_AT_PHDR`, `AUXV_AT_ENTRY`, `AUXV_AT_HWCAP`, `AUXV_AT_HWCAP2`, and FreeBSD HWCAP variants. Public APIs are the constructor, `GetAuxValue`, `DumpToLog`, and `GetEntryName`.

## Control flow
The header exposes a construction-time parse model: callers provide a `DataExtractor`, then query typed entries as optional 64-bit values. Private `ParseAuxv` owns population of the map.

## Dependencies
It depends on `lldb/Utility/DataExtractor.h`, `lldb/Utility/Log.h`, `<optional>`, and `<unordered_map>`.

## Integration points
Native and remote process plugins can use this wrapper after reading `/proc/<pid>/auxv` or equivalent core/process data.

## Risks
The enum intentionally mixes Linux and FreeBSD values where some numeric assignments diverge. Callers must ensure platform-specific entries are interpreted only in the correct OS context.

## Test/build signals
Compilation through ProcessUtility validates declarations. Functional signals come from tests that inspect auxv-derived process metadata or hardware capability detection.
