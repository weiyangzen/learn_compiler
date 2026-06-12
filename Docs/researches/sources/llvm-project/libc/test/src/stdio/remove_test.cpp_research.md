# Research: sources/llvm-project/libc/test/src/stdio/remove_test.cpp

## Purpose
This test validates `LIBC_NAMESPACE::remove` for regular files, directories, and nonexistent paths. It asserts both return values and errno-facing behavior through matcher helpers.

## Important APIs/data structures
The primary API is `remove(const char *)`. Setup and verification use `open`, `close`, `mkdirat`, and `access`; permissions use `S_IRWXU`, and directory-relative creation uses `AT_FDCWD`. `ErrnoCheckingTest` and `ErrnoSetterMatcher::{Succeeds,Fails}` provide errno-aware assertions.

## Control flow
`CreateAndRemoveFile` creates a file, closes it, confirms it exists, removes it, and confirms `access` fails with `ENOENT`. `CreateAndRemoveDir` follows the same pattern for a directory created with `mkdirat`. `RemoveNonExistent` calls `remove` on a missing literal path and expects `ENOENT`.

## Dependencies
The file includes LLVM libc wrappers for fcntl, stdio removal, stat directory creation, and unistd access/close, plus system stat and unistd macro headers. It relies on test helper path creation through `APPEND_LIBC_TEST` and `libc_make_test_file_path`.

## Integration points
The tests connect the ISO C `remove` surface to POSIX filesystem semantics for both unlink-like and rmdir-like targets. They also verify that errno propagation is visible through the shared LLVM libc errno test framework.

## Risks
Filesystem state can make repeated runs sensitive if stale files or directories remain at the generated paths. The test uses `ASSERT_GT(fd, 0)`, so a valid descriptor value of `0` would be treated as failure, although the test process normally has standard descriptors open.

## Test/build signals
The file contributes three tests under `LlvmLibcRemoveTest`. Passing means removal succeeds for created files and directories and fails with `ENOENT` for absent paths.
