# Research: sources/llvm-project/lldb/include/lldb/Target/PostMortemProcess.h

## Purpose
`PostMortemProcess.h` defines a base `Process` subclass for non-live debug sessions such as core dumps or recorded processes.

## Important APIs/Data Structures
`PostMortemProcess` derives from `Process`, inherits base constructors privately through `using Process::Process`, and provides a public constructor accepting target, listener, and core file. It stores `FileSpec m_core_file`. It overrides `IsLiveDebugSession` to return false and `GetCoreFile` to return the stored core file.

## Control Flow
Concrete postmortem process plugins can derive from this class and inherit common non-live process behavior. Construction initializes the base `Process` and records the core-file path. Calls that need to distinguish live from postmortem sessions use `IsLiveDebugSession`.

## Dependencies
The header depends on `lldb/Target/Process.h`.

## Integration Points
This base class integrates with core-file process plugins, target/listener process construction, process APIs that query core-file location, and generic code that avoids live-only behavior for postmortem sessions.

## Risks
Only common behavior is provided here; derived classes still need to implement core-specific memory, thread, register, and module behavior. Returning false for live sessions should prevent live-control operations, but callers must respect that signal.

## Test/Build Signals
Tests should instantiate concrete postmortem plugins and verify `IsLiveDebugSession`, `GetCoreFile`, and that live-only process operations are disabled or handled appropriately by derived implementations.
