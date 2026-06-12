# Research: sources/llvm-project/lldb/include/lldb/Utility/ZipFile.h

## Purpose
Declares a simple LLDB zip archive reader abstraction for opening archive paths and reading entries by name.

## Important APIs/Data Structures
`ZipFile` exposes static `Open`, destructor cleanup, `GetArchive`, and `Read`. Internally it wraps an archive handle through implementation-defined ownership in the source file.

## Control Flow
Consumers call `ZipFile::Open`, check the `Expected<std::unique_ptr<ZipFile>>`, then call `Read(path)` to obtain entry data in an `llvm::MemoryBuffer`.

## Dependencies
Depends on `lldb-private.h`, which supplies LLVM/LLDB support declarations and error types.

## Integration Points
Used where LLDB consumes zipped symbol bundles, debug packages, or other archive-backed resources.

## Risks
Archive lifetime and error propagation are implementation-critical. Entry paths need consistent normalization to avoid missing files or accepting unsafe paths. Large entries can allocate substantial memory.

## Test/Build Signals
Tests should open valid/invalid archives, read present/missing entries, verify error messages, and exercise cleanup after failed reads.
