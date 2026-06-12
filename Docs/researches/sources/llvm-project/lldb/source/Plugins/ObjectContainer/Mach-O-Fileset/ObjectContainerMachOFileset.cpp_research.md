# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Mach-O-Fileset/ObjectContainerMachOFileset.cpp

## Purpose
This file implements the Mach-O fileset object-container plugin, allowing LLDB to treat `MH_FILESET` binaries as containers of named Mach-O entries.

## Important APIs/data structures
Key APIs include `CreateInstance`, `CreateMemoryInstance`, `ParseHeader`, static `ParseHeader`, `GetModuleSpecifications`, `MagicBytesMatch`, `GetObjectFile`, and `FindEntry`. The important data structure is `Entry`, which stores fileset entry VM address, file offset, and entry identifier.

## Control flow
Creation validates Mach-O magic and `MH_FILESET` file type, constructs a container, and parses load commands. Header parsing determines byte order/address size, remaps or reads more bytes when load commands are not fully available, and scans `LC_FILESET_ENTRY` commands. Memory-backed parsing computes a slide from the `__TEXT` segment when a load address is known.

## Dependencies
The implementation depends on `SafeMachO` structures, LLDB `ObjectContainer`, `ObjectFile`, `ModuleSpec`, `Target`, data buffers, process memory reading, and standard optional handling.

## Integration points
The plugin registers file-backed and memory-backed creation callbacks. It feeds each fileset entry to `ObjectFile::GetModuleSpecifications` or `ObjectFile::FindPlugin`, tagging specs with the entry ID as object name.

## Risks
Malformed load command sizes can truncate parsing because the loop advances by `lc.cmdsize`. Slide calculation assumes a `__TEXT` `LC_SEGMENT_64` command is present before or during entry scanning. `GetObjectFile` passes a null extractor and length derived from the current extractor byte size, so insufficient mapped data could affect downstream plugin reads.

## Test/build signals
Tests should cover valid `MH_FILESET` files, memory-backed filesets with load-address slides, missing/truncated load commands, multiple `LC_FILESET_ENTRY` records, and object-name based entry selection.
