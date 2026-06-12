# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/ThreadMemory.cpp

## Purpose
This file implements memory-backed LLDB threads created by operating system plugins. Such threads may not correspond directly to a live native thread, but they can expose register state read from a memory address and optionally delegate metadata to a backing thread.

## Important APIs/data structures
Implemented methods include constructors for `ThreadMemoryProvidingNameAndQueue`, `ThreadMemory::~ThreadMemory`, `WillResume`, `ClearStackFrames`, `GetRegisterContext`, `CreateRegisterContextForFrame`, `CalculateStopInfo`, and `RefreshStateAfterStop`. `RegisterContextThreadMemory` is the register context used for frame zero.

## Control flow
`GetRegisterContext` lazily creates a `RegisterContextThreadMemory` using `m_register_data_addr`. `CreateRegisterContextForFrame` returns that context for concrete frame zero and asks the unwinder for older frames. `CalculateStopInfo` first tries a backing thread's private stop info if valid for this OS thread; otherwise it asks the process `OperatingSystem` plugin to create a stop reason. `RefreshStateAfterStop` delegates to the backing thread or invalidates all memory-backed registers.

## Dependencies
The implementation depends on `ThreadMemory.h`, `RegisterContextThreadMemory.h`, and LLDB `OperatingSystem`, `Process`, `RegisterContext`, `StopInfo`, and `Unwind` APIs.

## Integration points
OS plugins instantiate these classes when reconstructing user-level or kernel-reported threads. Backing-thread delegation keeps names, queues, resume notifications, and stop state synchronized when a memory thread corresponds to an existing native thread.

## Risks
The register data address may be invalid or stale; register reads then depend on `RegisterContextThreadMemory` error handling. Stop info transferred from a backing thread mutates its thread association with `SetThread(shared_from_this())`, so validity checks are essential. Queue override TODOs are in the header, not implemented here.

## Test/build signals
Tests should create OS-plugin memory threads, verify lazy register-context construction, non-zero frame unwind contexts, backing-thread stop info transfer, and register invalidation after stop. Build coverage requires linking this file with process utility and target components.
