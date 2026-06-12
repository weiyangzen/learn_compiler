# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_bsd.cpp

## Purpose
This file implements FreeBSD- and NetBSD-specific process-map enumeration and RSS profiling for the sanitizer `MemoryMappingLayout` interface. It is the BSD backend that replaces `/proc/self/maps` parsing with `sysctl`-backed kernel structures.

## Important APIs/Data Structures
`GetMemoryProfile` reads `kinfo_proc` or `kinfo_proc2` and reports resident-set usage via a callback. `ReadProcMaps` fills `ProcSelfMapsBuff` with serialized VM map data, and `MemoryMappingLayout::Next` decodes one `kinfo_vmentry` into a `MemoryMappedSegment`.

## Control Flow
`ReadProcMaps` first queries the needed buffer size with `internal_sysctl`, overallocates slightly, then reissues the call to fetch the VM map. `Next` walks `data_.current` through that buffer, translates BSD protection bits into sanitizer flags, optionally copies `kve_path`, advances by the entry size, and returns one segment at a time.

## Dependencies
It depends on `sanitizer_common.h`, `sanitizer_procmaps.h`, `internal_sysctl`, `MmapOrDie`, `UnmapOrDie`, and BSD kernel structs from `<sys/sysctl.h>` and `<sys/user.h>`. The file also relies on `ProcSelfMapsBuff` and `MemoryMappingLayoutData` from the shared procmaps infrastructure.

## Integration Points
This backend plugs directly into the shared `MemoryMappingLayout` constructor/destructor logic from `sanitizer_procmaps_common.cpp`. The RSS callback path feeds sanitizer memory-profile reporting, while segment iteration feeds loaded-module and symbolizer state.

## Risks
The code assumes `sysctl` succeeds and uses `CHECK` heavily, so malformed kernel responses are fatal. Struct-size handling differs between FreeBSD and NetBSD, and getting that stride wrong would corrupt iteration.

## Test/Build Signals
The file only builds under `SANITIZER_FREEBSD || SANITIZER_NETBSD`. Successful builds prove the right kernel headers and structure variants are available; runtime confidence comes from module dumping and profile reporting not tripping `CHECK`s.
