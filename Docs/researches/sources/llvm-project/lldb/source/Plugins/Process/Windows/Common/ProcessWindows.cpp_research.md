# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ProcessWindows.cpp

## Purpose
Implements LLDB's in-process Windows debugging plugin. It registers the `windows` process plugin when LLDB is not configured to use `lldb-server`, launches or attaches through `ProcessDebugger`, tracks Windows debug events, exposes memory and breakpoint/watchpoint operations, updates thread state, and wires ConPTY-based stdio for debuggee interaction.

## Important APIs and Data Structures
Key APIs are `ProcessWindows::CreateInstance`, `Initialize`, `Terminate`, `DoLaunch`, `DoAttachToProcessWithID`, `DoResume`, `DoDetach`, `DoDestroy`, `DoHalt`, `RefreshStateAfterStop`, `DoUpdateThreadList`, memory read/write/allocation methods, debug-delegate callbacks, and watchpoint enable/disable methods. Internal state includes `m_session_data` inherited from `ProcessDebugger`, `m_thread_list`, `m_watchpoints`, `m_watchpoint_ids`, `m_pty`, and the nested `IOHandlerProcessSTDIOWindows`.

## Control flow
Plugin creation rejects crash files and constructs `ProcessWindows`. Launch/attach installs a `LocalDebugDelegate`, starts debugging through `ProcessDebugger`, and records the process id. Debugger callbacks populate pending thread maps, notify the dynamic loader, set private process state, and handle exceptions. On stop, `RefreshStateAfterStop` selects the exception thread, adjusts PCs for software breakpoints, maps single-step events to trace or watchpoint stops, and creates exception stop info for other Windows exceptions. Resume walks Windows target threads and calls `TargetThreadWindows::DoResume`, then asks the debugger thread to continue the active exception.

## Dependencies
This file depends on LLDB process, target, module, dynamic loader, breakpoint, watchpoint, IO handler, Host Windows, ConPTY, and logging facilities. It also depends on local Windows-process helpers: `DebuggerThread`, `ExceptionRecord`, `LocalDebugDelegate`, `ProcessDebugger`, `TargetThreadWindows`, `ProcessWindowsLog`, and `MSVCRTCFrameRecognizer`. Native Windows APIs include process/module queries, events, thread suspension/resume, console input, pipes, and UTF conversion.

## Integration points
It integrates with the plugin manager as `windows`, with `DynamicLoaderWindowsDYLD` for executable/DLL load tracking, with LLDB stop-info machinery for breakpoints, trace, watchpoints, and exceptions, with `RegisterContextWindows` for hardware watchpoints, and with `m_stdio_communication` plus `IOHandler` for ConPTY input/output. `OnDebuggerConnected`, `OnLoadDll`, and `OnUnloadDll` are the main module-loading handoff points.

## Risks
The file is concurrency-heavy: debugger event callbacks, process state changes, stdio read threads, and UI input handling must synchronize correctly. Hardware watchpoints are per-thread, so new threads must inherit active slots and partial failures must roll back. Several code snippets in this checkout show duplicated tokens or lines, such as duplicate `Status &error`, duplicate `auto *reg_ctx`, and duplicated local declarations, which are direct build-risk signals in this source copy. Exception PC adjustment is architecture-sensitive and can misreport breakpoints if instruction sizes are wrong.

## Test/Build Signals
Build coverage should compile the Windows plugin for supported Windows targets and catch the duplicated-token risks. Behavioral tests should cover launch, attach, detach with stopped threads, software breakpoints, hard-coded breakpoints, single-step, watchpoints across new threads, DLL load/unload notifications, process exit output draining, and ConPTY stdin interrupt/quit behavior.
