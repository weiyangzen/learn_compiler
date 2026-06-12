# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_bsd.cpp

## Purpose
Provides FreeBSD and NetBSD implementations for reading process mappings and coarse memory profile data.

## Important APIs/Data Structures
- `GetMemoryProfile` uses `kinfo_proc` on FreeBSD or `kinfo_proc2` on NetBSD to report RSS through the callback.
- `ReadProcMaps` uses `sysctl` with `KERN_PROC_VMMAP` or `VM_PROC_MAP` to fill `ProcSelfMapsBuff`.
- `MemoryMappingLayout::Next` converts `kinfo_vmentry` fields into `MemoryMappedSegment` values.

## Control Flow
The file first queries mapping buffer size with `internal_sysctl`, allocates an oversized buffer, calls `sysctl` again, and records data length. Iteration casts the current pointer to `kinfo_vmentry`, copies start/end/offset/protection/path, then advances by the struct size appropriate to the OS.

## Dependencies
Requires BSD `sysctl`, `kinfo_vmentry`, process IDs, `PATH_MAX`, and sanitizer wrappers for allocation and sysctl. It shares parsing/caching behavior with `sanitizer_procmaps_common.cpp`.

## Integration Points
Feeds `MemoryMappingLayout` and module dumping for BSD sanitizer runtimes. The memory profile callback integrates with generic sanitizer stats/reporting.

## Risks
The implementation uses `CHECK` for sysctl failures and expects the kernel query to succeed. Buffer sizing uses `Size * 4 / 3`, which handles growth but still assumes mappings do not expand too much between calls. FreeBSD and NetBSD entry-size advancement differs and must match kernel ABI.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Build on both FreeBSD and NetBSD because the MIBs, structs, and RSS fields differ.
