# Research: sources/llvm-project/lldb/include/lldb/API/SBHostOS.h

## Purpose
`SBHostOS` exposes host operating-system helpers needed by public clients, especially paths to LLDB resources and coarse thread lifecycle notifications.

## Important APIs/Data Structures
It is a static-only utility class with `GetProgramFileSpec`, `GetLLDBPythonPath`, `GetScriptPath`, `GetLLDBPath`, `GetUserHomeDirectory`, `ThreadCreated`, `ThreadCancel`, and `ThreadDetach`.

## Control Flow
Clients call static path helpers to locate LLDB resources or call thread notification helpers when embedding LLDB with externally managed threads.

## Dependencies
Includes `SBDefines.h` and `SBFileSpec.h`. It depends on `PathType`, `thread_t`, and host-specific path/thread definitions.

## Integration Points
Used by embedders, Python/resource discovery, and thread-management bridges around LLDB's host layer.

## Risks
Host paths vary by install layout, platform, and environment. Thread notification functions are low-level and can be misused if callers pass invalid host thread handles.

## Test/Build Signals
Tests should verify resource paths on supported install layouts, home-directory fallback behavior, and that thread notification calls compile across host platforms.
