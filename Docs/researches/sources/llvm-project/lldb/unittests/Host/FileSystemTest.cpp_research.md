# Research: sources/llvm-project/lldb/unittests/Host/FileSystemTest.cpp

## Purpose
This file tests LLDB's `FileSystem` wrapper against both the real filesystem and a custom LLVM virtual filesystem.

## Important APIs/Data Structures
`DummyFile` implements `llvm::vfs::File` with status support. `DummyFileSystem` implements `llvm::vfs::FileSystem`, stores path-to-status entries, simulates regular files, directories, symlinks, broken symlinks, unreadable files, current working directory, real-path resolution, and directory iteration. Tests exercise `FileSystem` methods including `Resolve`, `Exists`, `Readable`, `GetByteSize`, `GetPermissions`, `MakeAbsolute`, `EnumerateDirectory`, `Open`, `DirBegin`, `GetStatus`, `IsDirectory`, and `IsLocal`.

## Control Flow
Initial tests compare nonexistent and actual executable modification times. `GetSimpleDummyFS` constructs a VFS with `/foo`, `/bar`, `/baz`, `/lux`, and `/qux`. Subsequent tests query existence, readability, size, permissions, absolute path conversion, resolution success/failure, directory enumeration filtering, errno conversion for real open failure, and empty `FileSpec` behavior across many APIs.

## Dependencies
The file depends on LLDB `FileSystem`, LLVM VFS/status/error support, `TestMainArgv0`, GoogleTest, and GoogleMock matchers.

## Integration Points
`FileSystem` is a central host abstraction used by modules, source lookup, object loading, expression include discovery, and tests that need VFS injection. This file validates both normal and edge-case API semantics.

## Risks
The dummy VFS approximates path handling with POSIX-style strings and may not cover all platform path rules. Broken symlink and unreadable-file behavior is simulated through status permissions, not actual OS access checks.

## Test/Build Signals
Passing tests show `FileSystem` correctly delegates to VFS/status APIs, handles empty paths as ENOENT-like failures, preserves errno categories on open failure, resolves relative paths, and enumerates directory entries as expected.
