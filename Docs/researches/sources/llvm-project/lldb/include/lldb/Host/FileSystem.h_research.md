# Research: sources/llvm-project/lldb/include/lldb/Host/FileSystem.h

## Purpose
Declares LLDB's host filesystem facade, wrapping real or virtual LLVM file systems plus LLDB path, tilde, buffer, and file-opening helpers.

## Important APIs/Data Structures
`FileSystem`, singleton `Instance`/`Initialize`/`Terminate`, symlink/readlink/resolve, `Fopen`, `Open`, directory iteration, status/time/size/permission/existence checks, absolute/canonical resolution, remove, data-buffer creation, executable resolution, home directory, and directory enumeration callbacks.

## Control Flow
Clients initialize a process-wide filesystem, optionally with a virtual filesystem or tilde resolver. Operations normalize `FileSpec`/`Twine` paths, delegate status and directory work to LLVM VFS, and create LLDB `File` or `DataBuffer` wrappers for contents.

## Dependencies
Uses `File`, `DataBuffer`, `FileSpec`, `LLDBAssert`, `Status`, `TildeExpressionResolver`, LLVM chrono/VFS, LLDB types, C stdio/stat, and optional state.

## Integration Points
Central file access point for host code, process launch, module discovery, source loading, and tests that inject virtual filesystems.

## Risks
Singleton initialization order matters. Real-path and tilde behavior differs across hosts and VFS implementations. `Resolve` can make paths absolute even if missing, which can surprise callers expecting existence checks.

## Test/Build Signals
Tests should cover VFS injection, path resolution, symlink/readlink, buffer creation with offsets, directory enumeration choices, home directory override, and open error handling.
