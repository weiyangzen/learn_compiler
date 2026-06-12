# Research: sources/llvm-project/lldb/source/Breakpoint/Watchpoint.cpp

## Purpose
This file implements LLDB watchpoints: target-owned stoppoints that monitor memory reads, writes, or modifications and optionally run callbacks, conditions, and value reporting.

## Important APIs/Data Structures
`Watchpoint` derives from `StoppointSite` and stores target reference, enabled/hardware flags, variable-watch state, ephemeral-disable counters, watch type flags, ignore count, callback options, optional condition expression, declaration/spec strings, type information, and old/new `ValueObject` snapshots. Nested `WatchpointEventData` carries watchpoint-changed events.

## Control Flow
Construction chooses a valid display type from the requested `CompilerType` or a C scratch type fallback, then captures the initial watched value if a process exists. Callback setters update `WatchpointOptions` and broadcast command-change events. Variable watchpoints can install a one-shot internal breakpoint on the return address to disable the watchpoint after the variable's lifetime. `ShouldStop` increments hit count and returns enabled state. Dumping prints address, size, state, type, resources, snapshots, conditions, callbacks, hit count, and ignore count depending on description level. Watch type, condition, enable state, and ignore count mutators broadcast events.

## Dependencies
The implementation depends on `Target`, `Process`, `ThreadSpec`, `UserExpression`, `CompilerType`, `TypeSystem`, `ValueObjectMemory`, `DumpValueObjectOptions`, `WatchpointResource`, `StoppointCallbackContext`, `Stream`, and LLDB logging.

## Integration Points
The target watchpoint list owns watchpoints, process plugins enable/disable hardware resources, stop handling invokes callbacks and conditions, and command/UI layers consume descriptions and watchpoint change events.

## Risks
Type fallback depends on a live scratch type system. Modify-only watchpoints compare old and current bytes and may report conservatively on read errors or size mismatches. Ephemeral mode relies on balanced temporary disable/enable behavior. Variable watchpoint disablers compare execution contexts, so frame selection and return-address resolution are sensitive. Event broadcasting assumes `shared_from_this` is valid.

## Test/Build Signals
This file is built into `lldbBreakpoint`. Tests should cover read/write/modify watchpoints, value snapshots, conditions, callbacks, ignore counts, variable lifetime disabling, event delivery, descriptions at all levels, and hardware-resource listing.
