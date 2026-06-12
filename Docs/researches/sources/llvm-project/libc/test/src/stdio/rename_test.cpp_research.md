# Research: sources/llvm-project/libc/test/src/stdio/rename_test.cpp

## Purpose
This file tests `LIBC_NAMESPACE::rename` for a successful file rename and the failure mode for a nonexistent source path.

## Important APIs/data structures
The primary API is `rename(const char *, const char *)`. File setup uses `open` with `O_WRONLY | O_CREAT`, `close`, `access`, and `S_IRWXU`. Assertions use `ErrnoCheckingTest` with `ErrnoSetterMatcher::Succeeds` and `Fails`.

## Control flow
`CreateAndRenameFile` creates `rename.test.file0`, closes it, verifies it exists, renames it to `rename.test.file1`, then checks that the new path exists and the old path reports `ENOENT`. `RenameNonExistent` attempts to rename `"non-existent"` to a generated target path and expects `ENOENT`.

## Dependencies
The test depends on LLVM libc fcntl, stdio rename, and unistd wrappers, plus Linux unistd macros and stat permission macros. It uses the libc unit test errno infrastructure.

## Integration points
The test bridges the C `rename` API to filesystem creation and access checks. It also uses generated test paths so the rename operation is isolated from the source tree.

## Risks
Existing target files could affect rename behavior if test artifacts are not isolated or cleaned. The file only tests regular files, not directories, overwriting existing targets, cross-device failures, or permission errors.

## Test/build signals
The file defines two `LlvmLibcRenameTest` tests. Passing confirms basic successful rename semantics and `ENOENT` reporting for missing source files.
