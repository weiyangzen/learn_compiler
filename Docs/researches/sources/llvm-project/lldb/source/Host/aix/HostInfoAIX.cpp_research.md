# Research: sources/llvm-project/lldb/source/Host/aix/HostInfoAIX.cpp

## Purpose

`HostInfoAIX.cpp` provides AIX-specific host-info initialization and program path discovery. It delegates most lifecycle behavior to POSIX/base host-info classes and reads AIX `/proc` metadata to identify the current LLDB executable.

## Important APIs and Data Structures

- `HostInfoAIX::Initialize()` calls `HostInfoPosix::Initialize()`.
- `HostInfoAIX::Terminate()` calls `HostInfoBase::Terminate()`.
- `HostInfoAIX::GetProgramFileSpec()` returns a cached `FileSpec` populated from the current process's `psinfo`.
- It uses `getProcFile(getpid(), "psinfo")`, `struct psinfo`, `pr_psargs`, and native `FileSpec` style.

## Control Flow

`GetProgramFileSpec()` keeps a static `FileSpec`. On each call it attempts to read the current process's `psinfo`, copies the buffer into a `psinfo` structure, treats the bounded `pr_psargs` string as the executable path, and updates the cached file spec if non-empty. It returns the cached value whether or not the current read succeeded.

## Dependencies

The file depends on `HostInfoAIX`, POSIX support, AIX `<sys/procfs.h>`, the AIX `getProcFile()` helper, LLVM `MemoryBuffer`, `StringRef`, and LLDB `FileSpec`.

## Integration Points

This file is selected for AIX by the host CMake configuration and contributes to `HostInfo` platform behavior. `GetProgramFileSpec()` is used by LLDB subsystems that need the debugger executable path for resource lookup, diagnostics, or host metadata.

## Risks

The implementation copies `sizeof(psinfo)` bytes without an explicit buffer-size check in this file, relying on procfs behavior. As in `Host.cpp`, using `pr_psargs` as a path can be sensitive to truncation or argument formatting. The static cache can preserve an older value if later procfs reads fail.

## Test/Build Signals

Build signals include AIX host-info compilation with procfs headers and support helpers. Runtime signals include correct `HostInfo::GetProgramFileSpec()` results for the LLDB binary, stable initialization/termination ordering, and graceful behavior if `/proc/<pid>/psinfo` is unavailable.
