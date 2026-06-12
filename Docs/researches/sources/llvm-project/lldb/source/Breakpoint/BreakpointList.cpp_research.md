# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointList.cpp

## Purpose

`BreakpointList.cpp` implements the target-owned collection of breakpoints. It assigns IDs, performs lookup and removal, broadcasts changes, updates breakpoints on module changes, and applies bulk operations under a recursive mutex.

## Important APIs and Data Structures

- `BreakpointList` stores `m_breakpoints`, `m_next_break_id`, `m_is_internal`, and `m_mutex`.
- Public APIs include `Add()`, `Remove()`, `RemoveAll()`, `RemoveAllowed()`, `SetEnabledAll()`, `SetEnabledAllowed()`, `FindBreakpointByID()`, `FindBreakpointsByName()`, `GetBreakpointAtIndex()`, `UpdateBreakpoints()`, `UpdateBreakpointsWhenModuleIsReplaced()`, `ClearAllBreakpointSites()`, `ResetHitCounts()`, and `GetListMutex()`.
- `NotifyChange()` calls `Target::NotifyBreakpointChanged()`.

## Control Flow

Adding a breakpoint takes the list lock, assigns a positive ID for user breakpoints or a negative ID for internal breakpoints, stores it, and optionally notifies. Removal finds by ID, optionally notifies, then erases. Bulk operations hold the lock and delegate to each `Breakpoint`. Name lookup validates breakpoint-name syntax first, then scans the list.

## Dependencies

The file depends on `BreakpointList`, `Breakpoint`, `Target`, `ArchSpec`, `ModuleList`, and LLVM error utilities.

## Integration Points

`Target` owns breakpoint lists and uses this file for user and internal breakpoint management. Module load/unload and replacement notifications are fanned out from here to each breakpoint.

## Risks

`RemoveAllowed()` sends removal notifications for every breakpoint when `notify` is true, even though only allowed breakpoints are erased; callers must account for this behavior. ID sign and monotonic assignment are part of observable LLDB behavior. Bulk operations can trigger nested breakpoint events while holding the recursive mutex.

## Test/Build Signals

Build signals include target/breakpoint linkage. Runtime signals include ID assignment tests for internal and external lists, add/remove event tests, lookup by ID/name, permission-respecting removal/disable behavior, module update propagation, and concurrent access guarded by the list mutex.
