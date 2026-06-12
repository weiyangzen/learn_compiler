# Research: sources/llvm-project/lldb/include/lldb/API/SBProcess.h

## Purpose
`SBProcess` is the central public handle for a debugged process. It covers process IO, state control, threads, queues, memory, events, images, core saving, instrumentation, structured data, and allocation/deallocation.

## Important APIs/Data Structures
The API includes `GetTarget`, thread and queue access, state/exit/process IDs, `Destroy`, `Continue`, `Stop`, `Kill`, `Detach`, `Signal`, `SendAsyncInterrupt`, memory read/write/allocation APIs, event classifiers, image load/unload, extended backtraces, `SaveCore`, `GetMemoryRegions`, `GetProcessInfo`, and `GetCoreFile`. It wraps `ProcessSP` and exposes many static event helpers.

## Control Flow
Targets launch/attach/load core to produce an `SBProcess`. Clients listen for process events, inspect stop state, select threads, read memory, continue/stop execution, and tear down or detach.

## Dependencies
Includes `SBDefines.h`, `SBError.h`, `SBProcessInfo.h`, `SBQueue.h`, `SBTarget.h`, and `<cstdio>`. It uses many SB wrappers including thread, memory region, unix signals, structured data, files, and save-core options.

## Integration Points
It is integrated with `SBTarget`, `SBThread`, `SBFrame`, event broadcasters/listeners, `SBPlatform`, queues, memory regions, core files, and scripted state forcing.

## Risks
Most operations are stateful and asynchronous. Memory and process-control calls can fail based on permissions, process state, remote transport, or target architecture. Event helper correctness is critical for clients.

## Test/Build Signals
Tests should cover launch/attach/core flows, thread enumeration, stop/continue/kill/detach, memory IO errors, event classification, queue enumeration, save-core options, and remote process behavior.
