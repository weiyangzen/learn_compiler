# Research: sources/llvm-project/lldb/unittests/Process/ProcessTraceTest.cpp

## Purpose
This file tests basic lifecycle behavior for LLDB trace processes.

## Important APIs and Data Structures
Important APIs are `ProcessTrace::Initialize`, `ProcessTrace::Terminate`, `Target::CreateProcess`, `Process::DidAttach`, `Process::GetState`, `PlatformLinux::CreateInstance`, `Platform::SetHostPlatform`, and `Debugger::CreateInstance`.

## Control Flow
The fixture initializes trace, filesystem, host-info, and Linux platform subsystems. Each test sets a Linux host platform, creates a debugger target for `i386-pc-linux`, then creates a process using plugin name `trace`. One test verifies a null crash/core file is accepted; the other calls `DidAttach` and expects the process state to become stopped.

## Dependencies
Dependencies include the process trace plugin, Linux platform plugin, debugger/target APIs, host info, file system, and GoogleTest.

## Integration Points
The file exercises trace process creation through the normal target process factory rather than direct constructor calls.

## Risks
Tests cover only minimal creation and attach state. They do not validate trace data ingestion or thread reconstruction.

## Test/Build Signals
Passing confirms the trace process plugin can be registered, selected by name, created without a core file, and transitioned to `eStateStopped` after attach.
