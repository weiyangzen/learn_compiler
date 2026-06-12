# Research: sources/llvm-project/lldb/source/Host/posix/FileSystemPosix.cpp

## Purpose
Provides POSIX-specific pieces of LLDB's `FileSystem` abstraction: device-null naming, symbolic link creation/resolution, and signal-retry wrappers for opening files.

## Important APIs/Data Structures
Exports `FileSystem::DEV_NULL = "/dev/null"` and implements `Symlink`, `Readlink`, `ResolveSymbolicLink`, `Fopen`, and `Open`.

## Control Flow
`Symlink` calls POSIX `symlink` with the destination path as the link target and source path as the link file. `Readlink` reads into a fixed `PATH_MAX` buffer, null-terminates the returned byte count, and writes a native `FileSpec`. `ResolveSymbolicLink` first obtains a canonical source path string, then calls `realpath` and stores the resolved result. `Fopen` and `Open` run through `llvm::sys::RetryAfterSignal` to tolerate interrupted syscalls.

## Dependencies
Depends on `FileSystem`, `FileSpec`, `Status`, LLVM errno/filesystem helpers, and POSIX `symlink`, `readlink`, `realpath`, `fopen`, and `open`.

## Integration Points
This file backs LLDB file operations on POSIX hosts and is called by launch redirection, pipe/socket helpers, plugin path resolution, and any code using `FileSystem::Instance()` for native opens.

## Risks
`PATH_MAX` buffers can truncate unsupported paths if callers pass very long paths. The `Symlink` parameter order is easy to misread because the method names are `src` and `dst` but POSIX `symlink` expects target then link path. `ResolveSymbolicLink` requires the path to exist because `realpath` resolves the whole path.

## Test/Build Signals
Tests should cover symlink/readlink round trips, broken symlinks, path resolution failures, EINTR-safe open/fopen behavior, and `/dev/null` consumers. Build failures would mostly involve platform `open` overloads or POSIX path constants.
