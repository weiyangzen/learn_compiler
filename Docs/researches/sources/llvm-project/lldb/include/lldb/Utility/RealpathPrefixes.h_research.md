# Research: sources/llvm-project/lldb/include/lldb/Utility/RealpathPrefixes.h

## Purpose
`RealpathPrefixes` caches source-path prefixes that are compatible after resolving symlinks. It helps LLDB avoid repeated expensive realpath checks while resolving source files.

## Important APIs/Data Structures
`lldb_private::RealpathPrefixes` stores a vector of prefix strings, a virtual file system pointer, and counters for source realpath attempts and compatible results. The public API includes construction with an optional `llvm::vfs::FileSystem`, `ResolveSymlinks`, `IncreaseSourceRealpathAttemptCount`, `GetSourceRealpathAttemptCount`, `IncreaseSourceRealpathCompatibleCount`, and `GetSourceRealpathCompatibleCount`.

## Control Flow
Callers pass `FileSpec` values to `ResolveSymlinks`, which consults or extends known realpath-compatible prefixes through the configured VFS. Counters track how often source realpath checks are attempted and how often they are considered compatible.

## Dependencies
The header depends on LLDB forward declarations, LLVM intrusive reference-counted pointers, LLVM virtual file system support, and standard optional/string/vector.

## Integration Points
This utility integrates with source lookup and path remapping code that must handle symlinked source trees. The VFS parameter supports tests and virtualized file systems as well as the real host file system.

## Risks
Prefix caching can be wrong if file-system state changes during a debugging session. Case sensitivity and platform path syntax must match `FileSpec` behavior. Counters are plain integers, so concurrent updates would need external synchronization.

## Test/Build Signals
Tests should use a virtual file system to cover symlink resolution, prefix reuse, missing paths, counter updates, and platform path variants. Build failures affect source path resolution code.
