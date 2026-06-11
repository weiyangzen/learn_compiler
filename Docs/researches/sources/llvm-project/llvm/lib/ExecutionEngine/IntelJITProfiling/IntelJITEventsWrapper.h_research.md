# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/IntelJITEventsWrapper.h

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/IntelJITEventsWrapper.h`
- Purpose: thin C++ wrapper around Intel `jitprofiling.h` APIs to allow dependency injection for testing.
- Important symbols: `IttEventType`, `IntelJITEventsWrapper`, method-pointer typedefs, wrappers `iJIT_NotifyEvent`, `iJitIttNotifyInfo`, `iJIT_RegisterCallbackEx`, `iJIT_IsProfilingActive`, `iJIT_GetNewMethodID`, `isAmplifierRunning`.
- Dependencies/configuration: directly includes external `jitprofiling.h`; default constructor binds to global Intel API functions, alternate constructor accepts function pointers.
- Integration role: decouples `IntelJITEventListener.cpp` from the concrete profiling library for tests and optional feature probing.
- Risks: `GetNewMethodID` returns `-1` through an unsigned return type when unavailable; `FinalizeThread`/`FinalizeProcess` function pointers are accepted in the constructor but not stored or exposed.
- Study notes: this is a seam for testability rather than a full abstraction layer.
