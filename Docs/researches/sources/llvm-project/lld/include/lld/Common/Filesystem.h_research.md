# Research: sources/llvm-project/lld/include/lld/Common/Filesystem.h

## Purpose
Declares shared filesystem helpers for output-file creation and cleanup.

## Important APIs/Data Structures
`unlinkAsync`, `tryCreateFile`, `openFile`, and `openLTOOutputFile` return error codes or `raw_fd_ostream` owners for linker outputs.

## Control Flow
Backends call these helpers when creating output artifacts or scheduling stale temporary files for removal.

## Dependencies
Depends on common LLVM string imports, LLVM raw streams, C++ memory, and system errors.

## Integration Points
Used by LTO output paths, map/reproducer/output helpers, and backend-specific file emission code.

## Risks
Asynchronous unlinking must not hide important failures for required outputs. File creation behavior must be platform-correct for Windows and POSIX semantics.

## Test/Build Signals
Filesystem-related lit tests and LTO output tests validate behavior; builds catch declaration drift.
