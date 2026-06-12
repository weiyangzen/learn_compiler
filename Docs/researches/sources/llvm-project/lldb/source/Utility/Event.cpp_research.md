# Research: sources/llvm-project/lldb/source/Utility/Event.cpp

## Purpose
`Event.cpp` implements LLDB event objects and common event-data payload types. It provides the data containers consumed by `Broadcaster` and `Listener` for asynchronous debugger communication.

## Important APIs/data structures
Key types are `Event`, `EventData`, `EventDataBytes`, `EventDataReceipt`, and `EventDataStructuredData`. Important APIs include event constructors, `Dump`, `DoOnRemoval`, data `Dump` methods, flavor strings, static extraction helpers such as `GetEventDataFromEvent`, byte accessors, and structured-data accessors for process/plugin/object references.

## Control flow
Events are constructed with an event type, optional broadcaster, and optional shared event-data payload. `Dump` prints broadcaster/type/data details. `DoOnRemoval` notifies event data when pending listener bookkeeping changes. Static payload helpers check event data flavor/type before returning specialized pointers or objects.

## Dependencies
The file depends on `Event.h`, `Broadcaster.h`, `DataExtractor.h`, `Endian.h`, `Listener.h`, `Stream.h`, `StreamString.h`, LLDB enumerations, and LLVM string helpers.

## Integration points
`Broadcaster` creates and routes `EventSP` objects, while `Listener` queues and removes them. Process events, structured data plugins, command events, and byte-message events use these payload classes.

## Risks
Flavor-based downcasting must stay consistent; returning the wrong payload type would corrupt event interpretation. Pending-listener removal behavior affects event lifetime and synchronization. Dumping must be robust against null broadcasters and null event data.

## Test/build signals
`Event.cpp` is built into `lldbUtility`. Tests should cover event dumping, data extraction by flavor, byte payload sizes, structured-data payload access, and removal callbacks during listener queue operations.
