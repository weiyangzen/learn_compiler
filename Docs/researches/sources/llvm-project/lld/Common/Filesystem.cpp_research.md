# Research: sources/llvm-project/lld/Common/Filesystem.cpp

## Purpose
This file implements shared filesystem helpers for lld output handling. It optimizes removal of existing output files, probes whether an output file can be created without committing it, and opens output streams for normal and LTO-generated files.

## Important APIs/Data Structures
`unlinkAsync` removes an existing regular file using platform-specific behavior. `tryCreateFile` creates a one-byte `FileOutputBuffer` without committing to test writability. `openFile` returns a `raw_fd_ostream` or emits an error. `openLTOOutputFile` first tries `raw_fd_stream` for read/seek/write support, falling back to write-only output.

## Control Flow
Before writing, callers may call `unlinkAsync` to make room for a new output. On Unix with parallelism enabled, it opens the file, unlinks it synchronously, then closes the descriptor on a detached thread so expensive final deletion happens in the background. On Windows, it tries a rename-to-temporary strategy to work around open files. `tryCreateFile` relies on `FileOutputBuffer`'s delayed commit behavior. Stream open helpers report through the common error handler.

## Dependencies
The file depends on lld filesystem declarations, error handling, LLVM config, file output buffers, filesystem/path utilities, parallel strategy, time profiler, Unix `unistd.h` where available, and C++ threading primitives.

## Integration Points
All lld drivers can use these helpers for output files, map files, reproducer files, and LTO temporary outputs. The COFF writer uses `FileOutputBuffer` directly but shares the same error-handling conventions.

## Risks
Asynchronous deletion is performance-oriented and best-effort; on Windows failure to rename/remove can leave workflow issues. Unix detached thread startup has synchronization to avoid old glibc exit races, but process shutdown behavior remains delicate. `tryCreateFile` is only a probe and cannot guarantee later commit success.

## Test/Build Signals
Tests should cover output overwrite behavior, unwritable paths, `-` and empty path handling, LTO output fallback, Windows open-file overwrite scenarios, and single-threaded Unix behavior. Build signals include platform macro correctness and filesystem API compatibility.
