# Research: sources/llvm-project/lldb/include/lldb/Host/windows/FileWindows.h

## Purpose
Declares the Windows native file implementation behind LLDB's `File` abstraction.

## Important APIs and Data Structures
`NativeFileWindows` derives from `NativeFileBase`, wraps `FILE*` or fd inputs, exposes waitable handles, sync/read/write, type id checks, terminal detection, fd duplication, stream writing, and Windows-console detection.

## Control Flow
Construction adapts CRT file descriptors or streams to Windows handles. Operations translate LLDB file calls into Windows/CRT APIs while preserving `Status`, offsets, and console behavior.

## Dependencies
Depends on `FileBase` plus Windows file and console APIs in the implementation.

## Integration Points
Integrates host file I/O, console streams, process redirection, and command output on Windows.

## Risks
CRT fd and Win32 HANDLE lifetimes can diverge. Console encoding, overlapped readiness, and offset writes need careful translation.

## Test/Build Signals
Signals include Windows host file tests, console output tests, process redirection tests, and full Windows LLDB builds.
