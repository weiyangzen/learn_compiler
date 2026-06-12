# Research: sources/llvm-project/lldb/include/lldb/Host/MemoryMonitor.h

## Purpose
Declares an abstract memory-pressure monitor with callback notification.

## Important APIs/Data Structures
`MemoryMonitor::Create`, `Start`, `Stop`, and `Callback`.

## Control Flow
A client creates a monitor with a callback, starts platform monitoring, and later stops it. The callback is invoked when the implementation detects relevant memory pressure.

## Dependencies
Uses standard function, memory, and utility headers.

## Integration Points
Optional host service for components that want to respond to memory pressure without hardcoding platform APIs.

## Risks
Callback threading and lifetime are implementation-dependent. Stop must prevent callbacks from accessing destroyed clients.

## Test/Build Signals
Tests should cover create availability, start/stop idempotence, callback invocation, and destruction while monitoring.
