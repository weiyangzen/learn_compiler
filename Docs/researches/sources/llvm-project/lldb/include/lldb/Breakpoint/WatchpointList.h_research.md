# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/WatchpointList.h

## Purpose
Declares the target-owned list of watchpoints. It assigns watchpoint IDs, supports lookup by address/spec/ID/index, and applies bulk operations.

## Important APIs/Data Structures
`WatchpointList` stores `std::list<WatchpointSP> m_watchpoints`, recursive mutex, and `m_next_wp_id`. APIs include `Add`, dumps/descriptions, `FindByAddress`, `FindBySpec`, `FindByID`, ID lookup helpers, indexed access, `Remove`, aggregate hit count, `ShouldStop`, size, `SetEnabledAll`, `RemoveAll`, list mutex access, and a locking iterable.

## Control Flow
Targets add watchpoints and receive assigned IDs. Stop handling finds the watchpoint by ID and asks it whether to stop. Commands use address/spec/ID/index lookup for listing, deletion, and updates.

## Dependencies
Depends on `Address`, `Iterable`, recursive mutexes, watchpoint shared pointers, and target/watchpoint friends.

## Integration Points
Owned by `Target`, manipulated by watchpoint commands and process plugins, and queried by stop-info code.

## Risks
List uniqueness by address/spec is only as strong as callers' checks. Notification flags must align with target/debugger event expectations. Recursive locking is required for concurrent command and event paths.

## Test/Build Signals
Watchpoint list/delete/enable tests, address/spec lookup tests, hit-count aggregation tests, and concurrent event command scenarios validate behavior.
