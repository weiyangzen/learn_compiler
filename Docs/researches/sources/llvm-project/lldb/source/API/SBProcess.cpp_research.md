# Research: sources/llvm-project/lldb/source/API/SBProcess.cpp

## Purpose
`SBProcess.cpp` implements the public process wrapper. It exposes process lifecycle control, thread/queue access, event helpers, stdio, memory search/read/write/allocation, image loading, crash/core support, process metadata, address masks, and scripted-process implementation access.

## Important APIs/data structures
`SBProcess` stores a weak pointer `m_opaque_wp` to `Process`. Important API groups include remote launch/attach, thread/queue enumeration and selection, state/exit/plugin/process IDs, continue/stop/destroy/kill/detach/signal, Unix signals, process event static helpers, memory search/read/write/allocation, image load/unload, extended crash/backtrace/runtime APIs, save-core overloads, memory-region APIs, process info, address-mask helpers, and `GetScriptedImplementation`.

## Control flow
Most methods lock `m_opaque_wp` to a `ProcessSP`, validate it, and often lock the target API mutex. Operations that need a stopped process use `Process::StopLocker::TryLock(&process_sp->GetRunLock())` and return "process is running" errors on failure. Lifecycle operations delegate to `Process::Resume`, `ResumeSynchronous`, `Destroy`, `Halt`, `Detach`, or `Signal`. Event helpers unpack `Process::ProcessEventData` or structured-data events. Save-core verifies process validity, option-process identity, stopped state, then calls `PluginManager::SaveCore`.

## Dependencies
Dependencies include `Process`, `Target`, `Thread`, `Queue`, `SystemRuntime`, `MemoryRegionInfo`, `PluginManager`, `StructuredDataImpl`, `ProcessInfo`, `State`, `AddressRangeListImpl`, `SBThread`, `SBQueue`, `SBMemoryRegionInfo`, `SBSaveCoreOptions`, `SBScriptObject`, `SBTrace`, `SBUnixSignals`, and error/stream/file wrappers.

## Integration points
`SBProcess` is central to LLDB's public debugger API. It connects target launch/attach flows, platform operations, events/listeners, memory inspection, thread/queue models, dynamic loader image operations, core-file saving, and scripting.

## Risks
The weak pointer can expire; many APIs return sentinel values or "invalid process" errors. Memory and image operations generally fail while the process is running. `WriteMemory` returns zero without setting an error when the process is invalid, unlike many read APIs. Save-core requires a stopped process and matching options. Thread/queue snapshots can be stale if stop-lock acquisition fails or if the process changes state.

## Test/build signals
Tests should cover invalid process behavior, connected-only remote launch/attach, async versus sync continue, stopped/running memory APIs, thread/queue selection, event extraction, image load/unload errors, save-core validation, address masks, and process info. Build signals include changes to `Process`, `StopLocker`, memory APIs, dynamic loader/platform APIs, and save-core plugin interfaces.
