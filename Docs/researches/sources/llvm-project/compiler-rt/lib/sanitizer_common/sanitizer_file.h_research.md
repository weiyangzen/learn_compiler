# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_file.h

## Purpose
`sanitizer_file.h` declares the sanitizer common filesystem abstraction. It separates file/report declarations from broader common runtime declarations so ports can disable or replace filesystem support more easily.

## Important APIs/Data Structures
`ReportFile` stores a lock, descriptor, path prefix, full report path, descriptor PID, and fallback state. `FileAccessMode` defines `RdOnly`, `WrOnly`, and `RdWr`. `FileCloser` is an RAII wrapper for `CloseFile`. The header declares low-level file operations, path queries, subprocess management, process waiting, and memory mapping helpers.

## Control Flow
The header itself has no executable control flow. Its declarations establish the expected lifecycle: open descriptors, read/write, close through `FileCloser`, set report paths, and map or unmap files through platform implementations.

## Dependencies
It includes `sanitizer_common.h`, `sanitizer_internal_defs.h`, `sanitizer_libc.h`, and `sanitizer_mutex.h`. These provide integer types, descriptor constants, string/file types, and locking primitives.

## Integration Points
`sanitizer_file.cpp` implements the report-path and read helpers for non-Fuchsia platforms. Platform-specific sources are expected to provide OS primitives such as `OpenFile`, `CreateDir`, `StartSubprocess`, and memory mapping. The global `report_file` is the shared report sink.

## Risks
Many declarations are implemented outside this header, so platform ports must provide a consistent contract. `ReportFile` fields are public for aggregate initialization but comments warn callers not to bypass methods. Descriptor ownership must be clear to avoid leaks or double closes.

## Test/Build Signals
Builds should catch missing platform implementations at link time. Runtime checks should exercise descriptor writes, file existence, directory creation, subprocess start/wait, and report-path behavior through the exported sanitizer interface.
