# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_file.h

## Purpose
This header declares the sanitizer runtime's filesystem abstraction, separated from broader common runtime headers so ports can disable filesystem support more easily.

## Important APIs/Data Structures
- `struct ReportFile` with state for log destination, path prefix, full path, owning PID, and fallback mode
- File primitives: `OpenFile`, `CloseFile`, `ReadFromFile`, `WriteToFile`
- Convenience RAII wrapper: `FileCloser`
- OS/path helpers: `FileExists`, `DirExists`, `CreateDir`, `FindPathToBinary`, `IsAbsolutePath`
- Process helpers: `StartSubprocess`, `IsProcessRunning`, `WaitForProcess`
- Mapping helpers: `MapFileToMemory`, `MapWritableFileToMemory`

## Control Flow
This is a declaration header. The only embedded behavior is `FileCloser`'s destructor, which guarantees `CloseFile(fd)` on scope exit.

## Dependencies
- `sanitizer_common.h` for shared runtime facilities and container types
- `sanitizer_internal_defs.h` for `fd_t`, `pid_t`, `OFF_T`, `uptr`
- `sanitizer_libc.h` for standard file descriptor constants
- `sanitizer_mutex.h` for `StaticSpinMutex`

## Integration Points
The header is the contract consumed by report writing, include-file parsing, subprocess launching, and file-backed coverage or symbolization utilities across sanitizer runtimes.

## Risks
- `ReportFile` fields are public for aggregate initialization; misuse outside the intended methods can violate invariants.
- Many declarations are OS-specific contracts; a port that omits implementations will fail at link time.

## Test/Build Signals
- The separation from `sanitizer_common.h` is itself a build signal for portability.
- `FileCloser` is the only inline behavioral element; most correctness is deferred to per-platform implementations and link-time completeness.
