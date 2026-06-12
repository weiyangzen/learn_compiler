# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_solaris.cpp

## Purpose
This file is the Solaris-specific mapping backend for `MemoryMappingLayout`. It reads `/proc/self/xmap` entries and converts Solaris `prxmap_t` records into sanitizer segments.

## Important APIs/Data Structures
`ReadProcMaps` maps the raw `/proc/self/xmap` contents into `ProcSelfMapsBuff`. `MemoryMappingLayout::Next` interprets each `prxmap_t`, populates `start`, `end`, `offset`, `protection`, and resolves `pr_mapname` through `/proc/self/path/...` when a filename is requested.

## Control Flow
The file opens `/proc/self/xmap`, reads its size, allocates a slightly larger mmap buffer to tolerate concurrent mapping changes, and reads the full content. `Next` walks fixed-size `prxmap_t` records, translates `MA_*` bits, handles unnamed mappings as empty filenames, and advances by `sizeof(prxmap_t)`.

## Dependencies
It depends on Solaris procfs headers, common runtime file wrappers such as `internal_open`, `internal_read`, `internal_readlink`, and the shared `MemoryMappedSegment` contract from `sanitizer_procmaps.h`.

## Integration Points
This backend plugs into the shared constructor/destructor and module-dumping logic in `sanitizer_procmaps_common.cpp`. The filename resolution path is especially important for symbolizer module matching.

## Risks
The implementation assumes procfs access succeeds and aborts on open/read/size failures. Path lookup can fail even for named mappings, in which case the code silently degrades them to anonymous segments.

## Test/Build Signals
It only builds under `SANITIZER_SOLARIS`. Runtime confidence comes from successful iteration over `/proc/self/xmap` and correct module filenames reaching later symbolizer stages.
