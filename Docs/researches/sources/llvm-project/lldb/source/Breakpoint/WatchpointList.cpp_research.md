# Research: sources/llvm-project/lldb/source/Breakpoint/WatchpointList.cpp

## Purpose
This file implements the target-level collection of logical watchpoints, including ID assignment, lookup, removal, event notification, and aggregate operations.

## Important APIs/Data Structures
`WatchpointList` stores `m_watchpoints`, `m_next_wp_id`, and a recursive mutex. It exposes lookup by address, spec, ID, and index; mutation through `Add`, `Remove`, `RemoveAll`, and `SetEnabledAll`; and iteration helpers such as `GetWatchpointIDs` and `GetListMutex`.

## Control Flow
`Add` locks, assigns a new ID, appends the watchpoint, and optionally broadcasts an added event. Lookup methods lock and scan the vector. Removal methods find by ID or clear all entries and optionally broadcast removed events before erasing. `ShouldStop` finds a watchpoint and delegates to `Watchpoint::ShouldStop`; if the ID no longer exists, it conservatively returns true.

## Dependencies
It depends on `Watchpoint`, `Target` event broadcasting, LLDB watchpoint IDs, `Stream`, and recursive mutex synchronization.

## Integration Points
Targets use this list as the authoritative logical watchpoint registry. Command completion, watchpoint commands, process watchpoint enable/disable code, and stop handling all query or mutate this list.

## Risks
`GetWatchpointIDs` iterates without taking the mutex in this implementation, unlike most other methods, so callers must account for concurrent mutation assumptions. Address lookup returns the first watchpoint whose range contains the address and does not handle overlapping watchpoints specially. ID assignment is local to the list and monotonically increases.

## Test/Build Signals
This file is part of `lldbBreakpoint`. Tests should cover add/remove notifications, ID lookup, address/spec lookup, overlapping ranges, remove-all behavior, enabling/disabling all watchpoints, and stop handling when a watchpoint has already been removed.
