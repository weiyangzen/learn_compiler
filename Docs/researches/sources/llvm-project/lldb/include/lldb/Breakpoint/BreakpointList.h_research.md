# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointList.h

## Purpose
Declares the target-owned list of logical breakpoints. It assigns breakpoint IDs, supports lookup/removal, and forwards module/process lifecycle updates to each breakpoint.

## Important APIs/Data Structures
`BreakpointList` stores `std::vector<BreakpointSP> m_breakpoints`, `m_next_break_id`, `m_is_internal`, and a recursive mutex. APIs include `Add`, `FindBreakpointByID`, indexed access, `FindBreakpointsByName`, `Remove`, `RemoveAll`, `RemoveAllowed`, `SetEnabledAll`, `UpdateBreakpoints`, `UpdateBreakpointsWhenModuleIsReplaced`, `ClearAllBreakpointSites`, `ResetHitCounts`, and `Breakpoints()` iterable.

## Control Flow
Targets add newly constructed breakpoints to this list and receive a unique ID. Module load/unload/replacement events are broadcast over the list so every breakpoint updates its locations. Removal paths optionally notify listeners and can honor delete permissions.

## Dependencies
Depends directly on `Breakpoint.h`, recursive mutexes, LLVM expected values, and LLDB module/architecture declarations reached through `Breakpoint`.

## Integration Points
`Target` owns public and internal `BreakpointList` instances. Command code queries by ID/name/index, process teardown calls `ClearAllBreakpointSites`, and module management invokes the update APIs.

## Risks
Concurrent access requires callers to respect the recursive mutex or locking iterable. Notification flags must stay consistent with internal breakpoint behavior. Removing allowed breakpoints must honor permissions instead of blindly erasing user-protected entries.

## Test/Build Signals
Signals include breakpoint list/delete/disable tests, named-breakpoint permission tests, module load/unload tests, and thread-safety issues under concurrent command/event handling. Header compile failures affect target and breakpoint command code.
