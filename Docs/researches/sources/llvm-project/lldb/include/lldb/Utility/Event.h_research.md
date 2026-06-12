# Research: sources/llvm-project/lldb/include/lldb/Utility/Event.h

## Purpose
`Event.h` defines LLDB's event payload abstraction and event object used by broadcasters and listeners. It is the shared packet that moves typed event bits plus optional structured data through LLDB's asynchronous notification system.

## Important APIs/Data Structures
`EventData` is the abstract base payload with `GetFlavor`, `Dump`, `GetLogChannel`, `ForwardEventToPendingListeners`, and `DoOnRemoval`. Concrete payloads include `EventDataBytes`, `EventDataReceipt`, and `EventDataStructuredData`. `Event` stores a broadcaster pointer, event type bit, `EventDataSP`, pending listeners, and a mutex. It exposes constructors, `Dump`, `GetData`, `SetData`, `GetType`, `SetType`, `BroadcasterIs`, `AddPendingListener`, `DoOnRemoval`, `Clear`, and `SetBroadcaster`.

## Control Flow
Broadcasters create `Event` instances with a type mask and optional payload, then listeners queue and later consume shared event pointers. Payload-specific static helpers safely extract typed data from an event. Removal triggers `EventData::DoOnRemoval`, which lets receipt predicates mark delivery or payloads perform cleanup.

## Dependencies
The header depends on `Broadcaster`, `Predicate`, `StructuredData`, LLDB forward declarations, LLVM `StringRef`, and standard chrono, memory, string, cstddef, and cstdint.

## Integration Points
It integrates directly with `Listener`, `Broadcaster`, process/thread state notifications, structured data plugins, and receipt-based synchronization. `EventDataStructuredData` bridges event delivery with process and plugin-owned structured data.

## Risks
Risks include stale raw broadcaster pointers, incorrect event masks, payload flavor mismatches, and deadlocks around pending-listener mutation. Receipt data must be removed to wake waiters. Shared ownership avoids many lifetime bugs but can hide cycles if payloads retain owners.

## Test/Build Signals
Relevant tests cover listener queues, broadcaster filtering, receipt wakeups, structured data extraction, and payload dump behavior. Build failures here affect much of LLDB's event and asynchronous process infrastructure.
