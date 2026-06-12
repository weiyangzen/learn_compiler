# Research: sources/llvm-project/lldb/source/Host/windows/FileSystem.cpp

## Purpose
Implements Windows-specific `FileSystem` operations for LLDB, including UTF-8 to UTF-16 path conversion, symbolic link helpers, native fopen/open, and the Windows null device name.

## Important APIs/Data Structures
Exports `FileSystem::DEV_NULL = "nul"` and `PATH_CONVERSION_ERROR`. Implements `Symlink`, `Readlink`, `ResolveSymbolicLink`, `Fopen`, and `Open`.

## Control Flow
`Symlink` converts both paths to wide strings, determines whether the target is a directory, and calls `CreateSymbolicLinkW`. `Readlink` opens the reparse point with `FILE_FLAG_OPEN_REPARSE_POINT`, calls `GetFinalPathNameByHandleW`, converts the result to UTF-8, and stores a native `FileSpec`. `ResolveSymbolicLink` is explicitly unimplemented. `Fopen` uses `_wfopen_s`, and `Open` uses `_wsopen_s` with `_SH_DENYNO`.

## Dependencies
Depends on LLDB `FileSystem`, `FileSpec`, `Status`, Windows APIs, `AutoHandle` include support, and LLVM UTF conversion.

## Integration Points
Backs file opens and symlink operations for Windows host code, including process launch stdio, command files, Python path setup, and any generic `FileSystem::Instance()` consumers.

## Risks
Windows symlink creation can require privileges or developer mode depending on OS policy. `ResolveSymbolicLink` always fails, so callers requiring full resolution need alternate paths. `Readlink` returns final DOS-style normalized paths, not necessarily the original link target text.

## Test/Build Signals
Tests should cover UTF-8 path conversion, file and directory symlink creation, readlink failures, `_wsopen_s` mode filtering, and null device consumers. Build signals are Windows SDK filesystem APIs and `_SH_DENYNO`.
