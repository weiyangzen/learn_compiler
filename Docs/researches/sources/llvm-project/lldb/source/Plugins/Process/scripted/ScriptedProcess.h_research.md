# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedProcess.h

## Purpose
Declares the `ScriptedProcess` LLDB process plugin, which lets scripts provide process state for launch, attach, memory, threads, breakpoints, loaded images, and metadata.

## Important APIs and Data Structures
The class derives from `Process` and exposes plugin factory methods, lifecycle overrides (`DoLaunch`, `DoAttach`, `DoResume`, `DoDestroy`, `RefreshStateAfterStop`), memory APIs (`DoReadMemory`, `DoWriteMemory`, `DoGetMemoryRegionInfo`, `GetMemoryRegions`), thread-list update, process info, loaded library, metadata, and `ForceScriptedState`. It stores `ScriptedMetadata` and a `ScriptedProcessInterfaceUP`.

## Control Flow
The plugin is created from target launch metadata, creates a script-side process object through the active `ScriptInterpreter`, and then routes process operations through `GetInterface()`. Stop-state forcing preloads dynamic-library data before setting stopped state to avoid module loading during process-state transition.

## Dependencies
Includes `Process`, `ConstString`, `ScriptedMetadata`, `State`, `Status`, `ScriptedThread.h`, and `<mutex>`. It depends on `ScriptedProcessInterface` supplied by the interpreter and on LLDB target/process abstractions.

## Integration Points
Integrates with the global process plugin registry under `ScriptedProcess`, the target launch/attach machinery, the thread list through `ScriptedThread`, and script interpreter implementations such as Python. It also exposes `GetImplementation` so callers can reach the underlying script object.

## Risks
The class trusts script-returned state for process identity, memory, threads, and loaded images. Inconsistent scripted data can produce invalid thread lists, stale PIDs, wrong module load addresses, or incorrect state transitions. The interface pointer is asserted rather than recovered in most paths.

## Test/Build Signals
Build signals include successful registration as a process plugin and virtual override compatibility with `Process`. Tests should cover launch, attach, resume, memory read/write, thread-list population, queue updates, dynamic library loading, metadata, and unsupported reverse execution.
