# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/LinuxProcMaps.cpp

## Purpose
`LinuxProcMaps.cpp` parses Linux `/proc/<pid>/maps` and `/proc/<pid>/smaps` text into LLDB `MemoryRegionInfo` records.

## Important APIs/data structures
It implements `ParseLinuxMapRegions` and `ParseLinuxSMapRegions`. Internally it uses `ParseMemoryRegionInfoFromProcMapsLine`, `MapsKind`, `StringExtractor`, `llvm::Expected<MemoryRegionInfo>`, and callback-driven reporting.

## Control flow
Map parsing splits input by newline and parses each header line. The parser extracts address range, permissions, sharing mode, offset/device/inode, and optional pathname. Smaps parsing tracks the current region, consumes property lines, and augments regions with `VmFlags` memory-tag/shadow-stack data and `ProtectionKey`.

## Dependencies
It depends on `LinuxProcMaps.h`, `MemoryRegionInfo`, `Status`, `StringExtractor`, `llvm::StringRef`, and `<optional>`.

## Integration points
Linux process plugins use these functions to populate memory region lists and to discover MTE-tagged memory, shadow stacks, and protection keys.

## Risks
The parser is strict for malformed range and permission fields but tolerant of unknown sharing characters. Smaps property/header detection depends on the left side of `:` containing no spaces.

## Test/build signals
Linux memory-region tests should cover maps and smaps formats, invalid permissions, pathnames with spaces, VmFlags `mt` and `ss`, and protection-key parsing.
