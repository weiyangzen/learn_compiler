# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolEvents.h

## Purpose
This header declares DAP event body structures used by lldb-dap, including capability changes, module changes, invalidation, memory updates, and stopped notifications.

## Important APIs/Data Structures
- `CapabilitiesEventBody` carries changed `Capabilities`.
- `ModuleEventBody` carries a `Module` and reason enum.
- `InvalidatedEventBody` carries invalidated areas plus optional thread/frame scope.
- `MemoryEventBody` carries memory reference, offset, and byte count.
- `StoppedReason` enumerates adapter stop classifications.
- `StoppedEventBody` carries reason, description, thread, focus hints, text, all-thread state, and hit breakpoint IDs.

## Control Flow
The header declares pure data contracts. Event helper code populates these bodies, then `ProtocolEvents.cpp` serializes them into DAP JSON.

## Dependencies
It depends on protocol types, LLDB invalid constants and typedefs, LLVM JSON, and C++ optional/vector/cstdint.

## Integration Points
Execution-control handlers, breakpoint handling, variable/memory mutation, module loading, and capability negotiation all produce these event bodies.

## Risks
Events are capability-dependent in DAP; callers must only send invalidated and memory events when the client supports them. `StoppedEventBody::reason` defaults to uninitialized, so event construction must set it before serialization.

## Test/Build Signals
Tests should confirm event bodies serialize correctly when populated by event helpers. Build signals include all event producers compiling against these struct definitions.
