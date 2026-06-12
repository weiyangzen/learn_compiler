# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_posix.cpp

## Purpose
Implements POSIX sanitizer runtime helpers that do not require higher-level libc behavior. The file wraps memory mapping, file I/O, process-map inspection, path handling, signal-context decoding, fd reservation, and named mapping decoration behind sanitizer-common APIs.

## Important APIs/Data Structures
- Memory APIs: `GetMmapGranularity`, `MmapOrDie`, `UnmapOrDie`, `MmapOrDieOnFatalError`, `MmapAlignedOrDieOnFatalError`, `MmapNoReserveOrDie`, `MmapFixedOrDie`, `MmapFixedOrDieOnFatalError`, `MprotectNoAccess`, `MprotectReadOnly`, `MprotectReadWrite`, and `MprotectMallocZones`.
- File APIs: `OpenFile`, `CloseFile`, `ReadFromFile`, `WriteToFile`, `MapFileToMemory`, and `MapWritableFileToMemory`.
- Mapping/proc helpers: `MemoryRangeIsAvailable`, `DumpProcessMap`, `GetCodeRangeForFile`, `MmapNamed`, `GetNamedMappingFd`, and `DecorateMapping`.
- Path and signal helpers: `GetPwd`, `IsPathSeparator`, `IsAbsolutePath`, `SignalContext::GetAddress`, `SignalContext::IsMemoryAccess`, `SignalContext::GetType`, and `SignalContext::Describe`.
- Descriptor helpers: `ReserveStandardFds`, `ShouldMockFailureToOpen`, and `OpenReadsVaArgs`.
- `ReportFile::Write` serializes output and writes through `internal_write`.

## Control Flow
Mapping helpers round sizes to page boundaries, call `MmapNamed`/`internal_mmap`, detect `internal_iserror`, and either return memory, return `nullptr` for tolerated `ENOMEM`, or report and die. Aligned allocation maps a larger region, computes the aligned interior, then unmaps leading and trailing fragments. File helpers translate `FileAccessMode` to open flags, reserve fds outside `0..2`, and return sanitizer invalid-fd sentinels on error. Process-map helpers iterate `MemoryMappingLayout`. Named mappings either replace anonymous mappings with a temporary `/dev/shm` fd on Linux or decorate Android anonymous VMAs with `prctl`.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_file.h`, `sanitizer_flags.h`, `sanitizer_libc.h`, `sanitizer_posix.h`, and `sanitizer_procmaps.h`.
- Uses POSIX headers for `errno`, `fcntl`, `signal`, and `sys/mman`.
- Depends on internal syscall wrappers from `sanitizer_posix.h`, reporting helpers, page-size helpers, `common_flags()`, `MemoryMappingLayout`, `MemoryMappedSegment`, and mmap accounting.

## Integration Points
This file backs shared sanitizer APIs declared in `sanitizer_common.h` and `sanitizer_posix.h`. Allocators rely on its mapping functions and mmap accounting. Report generation and symbolization use process-map dumping and code-range lookup. File utilities and report sinks use its open/read/write wrappers. Linux/Android proc-map decoration integrates with `decorate_proc_maps` to make sanitizer mappings identifiable.

## Risks
- `MemoryRangeIsAvailable` is explicitly thread-unsafe and assumes early shadow mapping typically occurs before many threads exist.
- Fixed mappings use `MAP_FIXED`, which can overwrite existing mappings if callers pass an unsafe address.
- `ReserveStandardFds` duplicates low descriptors and closes originals; misuse can disturb process stdio assumptions.
- Named mapping via `/dev/shm` depends on filesystem availability and careful unlinking; Android decoration depends on `prctl` support.
- `MapFileToMemory` checks non-empty files and returns `nullptr` on mmap error after opening, so callers must handle partial setup.

## Test/Build Signals
Useful coverage includes mmap failure paths, noreserve/fixed/aligned mapping behavior, mmap accounting, process-map dumping, file open/read/write wrappers, fd reservation, signal-context decoding, `/proc` open failure emulation, Linux named mappings, and Android VMA naming. POSIX builds across Linux, Android, Apple, FreeBSD, and AIX-like branches catch platform flag issues.
