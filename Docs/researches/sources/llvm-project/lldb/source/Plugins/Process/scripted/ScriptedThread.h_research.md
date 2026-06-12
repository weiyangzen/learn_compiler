# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedThread.h

## Purpose
Declares `ScriptedThread`, LLDB's thread subclass for script-backed processes and artificial stack frames.

## Important APIs and Data Structures
Important APIs include static `Create`, `GetRegisterContext`, `CreateRegisterContextForFrame`, `LoadArtificialStackFrames`, `CalculateStopInfo`, name/queue accessors, `RefreshStateAfterStop`, and `FetchThreadExtendedInfo`. It stores a `ScriptedProcess` reference, `ScriptedThreadInterfaceSP`, script object, and cached `DynamicRegisterInfo`.

## Control Flow
A scripted process creates threads through `ScriptedThread::Create`, then LLDB asks the thread for register contexts, stop info, stack frames, and extended info. The class delegates each data query to the script interface, caches register metadata, and uses base `Thread` behavior for stack-frame clearing and lifecycle destruction.

## Dependencies
Includes `ScriptedProcess.h`, `RegisterContextMemory`, `ScriptInterpreter`, `DynamicRegisterInfo`, and `Thread`. The declaration depends on the process plugin, script-thread interface, and LLDB register-context abstractions.

## Integration Points
Integrates script-provided thread state into `ThreadList`, `StackFrameList`, stop handling, queue naming, and register access. It also creates scripted frame interfaces when the script reports artificial scripted frame objects.

## Risks
Thread identity, stop reasons, register metadata, and stack frames are script-controlled. Missing register data prevents thread creation in `ScriptedProcess`, and malformed stop dictionaries can lead to absent stop info. The header also creates tight coupling with `ScriptedProcess` via friendship and stored reference lifetime.

## Test/Build Signals
Build signals include override compatibility with `Thread` and successful inclusion from `ScriptedProcess`. Tests should create scripted threads through both class-name and existing-object paths, validate register context creation, artificial frames, stop reasons, queue names, and extended info.
