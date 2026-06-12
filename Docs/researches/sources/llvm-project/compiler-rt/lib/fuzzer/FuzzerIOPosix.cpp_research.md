# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerIOPosix.cpp

## Purpose
Provides the POSIX/Fuchsia implementation of libFuzzer filesystem and low-level file descriptor helpers. It normalizes file discovery, path manipulation, temporary directory lookup, artifact cleanup, and raw stderr printing behind the `FuzzerIO` interface.

## Important APIs and Data Structures
Key APIs are `IsFile`, `IsDirectory`, `FileSize`, `Basename`, `DirName`, `TmpDir`, `ListFilesInDirRecursive`, `IterateDirRecursive`, `OpenFile`, `CloseFile`, `DuplicateFile`, `RemoveFile`, `RenameFile`, `MkDir`, `RmDir`, `RawPrint`, and `getDevNull`. The implementation uses `stat`, `opendir`, `readdir`, `dirname`, `fdopen`, `dup`, `unlink`, and `mkdir`.

## Control Flow
Recursive directory listing checks directory epochs first, opens the directory, pushes regular files and symlinks, and descends into non-dot directories. `IterateDirRecursive` wraps recursive traversal with pre/post directory callbacks and a file callback.

## Dependencies
Compiled when `LIBFUZZER_POSIX || LIBFUZZER_FUCHSIA` is true. It depends on `FuzzerPlatform.h`, `FuzzerExtFunctions.h`, `FuzzerIO.h`, and POSIX headers.

## Integration Points
Used by corpus loading/reloading, artifact writing, merge control files, output corpus operations, and coverage reporting filters.

## Risks
`readdir` `d_type` can be `DT_UNKNOWN`, so fallback `stat` behavior matters. `DirName` copies into a mutable buffer for `dirname`. Recursive traversal skips dot-prefixed directories, which can hide intentionally named corpus subdirectories.

## Test and Build Signals
Build is gated by platform macros. Useful checks are libFuzzer unit tests that exercise corpus directory scanning, artifact paths, and POSIX-only command/output behavior.
