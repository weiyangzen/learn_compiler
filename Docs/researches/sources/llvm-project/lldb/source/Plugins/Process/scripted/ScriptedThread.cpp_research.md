# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedThread.cpp

## Purpose
Implements scripted thread creation, register context construction, artificial stack-frame loading, stop-info synthesis, and extended-info retrieval.

## Important APIs and Data Structures
Key APIs are `Create`, `CreateRegisterContextForFrame`, `LoadArtificialStackFrames`, `CalculateStopInfo`, `GetDynamicRegisterInfo`, and `FetchThreadExtendedInfo`. Data structures include `StructuredData::Dictionary` and `Array` payloads from scripts, `RegisterContextMemory`, `DataBufferHeap`, `StackFrameList`, `StopInfo`, and `DynamicRegisterInfo`.

## Control Flow
`Create` builds a script-thread interface from the process interface, obtains the thread plugin class name when needed, instantiates the script object, and reads the TID. Register context creation asks the script for raw register bytes, wraps them in a `DataBufferHeap`, and loads them into `RegisterContextMemory`. Artificial frames are loaded from an array of dictionaries with `pc` or from script-frame objects; inline frames are synthesized and the stack is marked fully fetched. Stop info reads a `type` and `data` dictionary and creates breakpoint, signal, trace, exception, or Mach exception stop info.

## Dependencies
Depends on `ScriptedFrame`, `RegisterContextThreadMemory`, `StopInfoMachException`, `OperatingSystem`, `Process`, `RegisterContext`, `StopInfo`, `Unwind`, `DataBufferHeap`, and logging. It uses LLVM errors, `std::optional`, and script-interface helpers.

## Integration Points
Connects scripted process thread-list updates with LLDB stack, register, stop, and queue subsystems. It also bridges scripted frame providers into normal `StackFrameList` entries and supports OS/plugin-style extended thread information.

## Risks
Malformed script payloads are the main risk: nonnumeric TIDs, empty register data, frame arrays without `pc`, invalid stop-reason dictionaries, wrong signal fields, or bad register info can abort thread population. Returning `false` for some stop errors can lose diagnostics. Marking all frames fetched prevents fallback unwinding beyond scripted frames.

## Test/Build Signals
Build signals include successful construction of `RegisterContextMemory` and `StopInfo` variants. Tests should cover dictionary and scripted-object frame creation, inline-frame synthesis, empty frame arrays, each stop reason type, Mach exception payloads on Apple, invalid register data, and extended-info arrays.
