# Research: sources/llvm-project/lldb/unittests/Utility/MockSymlinkFileSystem.h

## Purpose
Provides a small LLVM virtual filesystem mock for tests that need deterministic symlink realpath behavior.

## Important APIs/Data Structures
Defines `lldb_private::MockSymlinkFileSystem`, deriving from `llvm::vfs::FileSystem`. It stores one optional symlink `FileSpec`, one realpath `FileSpec`, and a `FileSpec::Style`.

## Control Flow
`getRealPath` compares the requested path as a `FileSpec` against the configured symlink. On match it writes the configured realpath into the output buffer; otherwise it returns the input path unchanged. Other VFS operations return `operation_not_permitted` or empty iterators because tests only need realpath resolution.

## Dependencies
Depends on `lldb/Utility/FileSpec.h` and `llvm/Support/VirtualFileSystem.h`.

## Integration Points
Used by `FileSpecListTest.cpp` and `RealpathPrefixesTest.cpp` to exercise symlink-aware source matching without touching the host filesystem.

## Risks
It supports only a single mapping and intentionally does not model filesystem status/open/directory behavior. Tests relying on more realistic VFS behavior need another mock.

## Test/Build Signals
Build failures indicate VFS interface drift. Runtime failures in dependent tests can expose path-style or realpath comparison issues.
