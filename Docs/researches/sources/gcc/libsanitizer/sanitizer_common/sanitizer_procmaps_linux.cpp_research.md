# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_linux.cpp

## Purpose
This is the Linux-specific parser for `/proc/self/maps`. It provides the lowest-level mapping reader used by the shared procmaps logic on Linux targets.

## Important APIs/Data Structures
`ReadProcMaps` fills a `ProcSelfMapsBuff` from `/proc/self/maps`. `MemoryMappingLayout::Next` parses one textual line into `MemoryMappedSegment` fields including address range, permissions, sharing mode, file offset, and optional pathname.

## Control Flow
`ReadProcMaps` uses `ReadFileToBuffer` and explicitly sets an empty/null buffer on failure. `Next` walks `data_.current` to the next newline, parses hex addresses and mode characters in sequence, skips device/inode fields, tolerates QEMU's missing trailing space, copies the filename if requested, and advances to the next line.

## Dependencies
It depends on the parse helpers declared in `sanitizer_procmaps.h`, shared runtime I/O helpers, and the common `MemoryMappingLayoutData` state initialized by `sanitizer_procmaps_common.cpp`.

## Integration Points
The parsed mappings feed module discovery, code-range lookup, and any feature that relies on `MemoryMappingLayout` under Linux. Failures also interact with the shared cache fallback path in the common implementation.

## Risks
Parsing is strict and uses `CHECK` after nearly every delimiter, so unexpected `/proc/self/maps` formatting changes are fatal. Anonymous or special mappings may have empty filenames, which downstream code must tolerate.

## Test/Build Signals
The file only builds for `SANITIZER_LINUX`. Practical runtime validation is successful traversal of process mappings and lack of parser crashes on varied kernel and emulator outputs.
