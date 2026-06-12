# Research: sources/llvm-project/lldb/source/Host/common/FileCache.cpp

## Purpose
`FileCache.cpp` implements a singleton map from LLDB `user_id_t` handles to host `File` objects. It provides open, close, positioned read, and positioned write operations for host files exposed through debugger-facing APIs.

## Important APIs and Data Structures
`FileCache::GetInstance` lazily allocates a process-global `FileCache`. `OpenFile`, `CloseFile`, `ReadFile`, and `WriteFile` are the main APIs. Internally, `m_cache` maps a file descriptor value to a `FileUP`.

## Control Flow
`OpenFile` rejects an empty `FileSpec`, opens through `FileSystem::Instance().Open`, extracts the native descriptor from the resulting file, stores ownership in `m_cache`, and returns the descriptor as the user id. `CloseFile`, `ReadFile`, and `WriteFile` validate the id against `UINT64_MAX`, find the backing file, reject null entries, and then perform the requested operation. Read/write seek to the requested offset first and return `UINT64_MAX` on failure.

## Dependencies
The implementation depends on LLDB `File`, `FileSystem`, `FileSpec`, `Status`, `FileUP`, and `lldb::user_id_t`.

## Integration Points
This cache is useful where a stable debugger-visible file id needs to represent an open host file across multiple calls, such as remote/platform file operations. It relies on `FileSystem::Open` and the native file implementation for actual IO behavior.

## Risks
The singleton is lazily allocated and never explicitly freed. The map key is the OS descriptor number; if a descriptor is externally reused or duplicated outside the cache, ids can be confusing. There is no visible locking in this file, so concurrent use requires external serialization or a thread-safety guarantee from higher layers. Positioned IO is implemented by seek plus read/write, not atomic pread/pwrite.

## Test/Build Signals
Tests should cover invalid ids, empty paths, open errors, read/write after close, seek failures, and partial read/write propagation. Build signals are limited to availability of the common `FileSystem` and `File` abstractions.
