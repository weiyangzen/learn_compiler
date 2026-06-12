# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Universal-Mach-O/ObjectContainerUniversalMachO.cpp

## Purpose
This file implements LLDB's universal Mach-O container reader, selecting a single architecture slice from a fat Mach-O file and forwarding that slice to object-file plugins.

## Important APIs/data structures
Key APIs are `CreateInstance`, `MagicBytesMatch`, `ParseHeader`, `GetNumArchitectures`, `GetArchitectureAtIndex`, `GetObjectFile`, and `GetModuleSpecifications`. It stores a `fat_header` and a vector of `FatArch` wrappers supporting both 32-bit `fat_arch` and 64-bit `fat_arch_64` records.

## Control flow
Creation requires incoming data and fat magic. Header parsing forces big-endian byte order, reads the fat header, indexes each slice record, and clears extractor data afterward because parsed metadata is cached. Object extraction chooses the module architecture or default target architecture, first by exact match and then compatible match, and calls `ObjectFile::FindPlugin` on the selected slice.

## Dependencies
The implementation depends on Mach-O structures from `SafeMachO`, LLDB `Target`, `ObjectFile`, `ModuleSpec`, `ArchSpec`, data extractors, and plugin management.

## Integration points
It registers as the `mach-o` object-container plugin. Module-spec enumeration delegates each slice to `ObjectFile::GetModuleSpecifications`, while object extraction delegates the selected slice to `ObjectFile::FindPlugin`.

## Risks
`ParseHeader` returns true even when magic is not one of the non-swapped values after clearing the header, relying on callers to call `MagicBytesMatch` first. Slice bounds checks in module-spec enumeration compare offsets against total file size but malformed sizes can still require downstream validation. Architecture selection can pick a default slice if the module architecture is unset.

## Test/build signals
Tests should cover FAT_MAGIC and FAT_MAGIC_64, exact and compatible architecture selection, unset module architecture fallback, truncated fat headers, and nested universal objects inside archives.
