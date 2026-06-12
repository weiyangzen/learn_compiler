# Research: sources/llvm-project/lldb/include/lldb/Host/posix/FilePosix.h

## Purpose
Declares the POSIX native file implementation behind LLDB's cross-platform `File` abstraction.

## Important APIs and Data Structures
`NativeFilePosix` derives from `NativeFileBase`, can wrap `FILE*` or fd handles, and overrides file-spec lookup, waitable handle access, sync, positional read/write, runtime type id checks, and interactive/terminal detection.

## Control Flow
Construction wraps an existing stream or descriptor with ownership rules. File operations forward to POSIX APIs while maintaining LLDB's `Status` and offset contracts.

## Dependencies
Depends on `FileBase`, `FileSpec`, LLDB open options, and POSIX file-descriptor semantics.

## Integration Points
Integrates host file I/O with command output, process stdio redirection, module loading, and any subsystem that works through the common `File` interface.

## Risks
Ownership transfer, terminal detection, offset-preserving reads/writes, and EINTR/short I/O handling are the key risks.

## Test/Build Signals
Signals include host file unit tests, process launch redirection tests, and POSIX LLDB builds.
