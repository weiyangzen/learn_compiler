# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointIDList.cpp

## Purpose

`BreakpointIDList.cpp` implements a container for breakpoint IDs and the command parser helper that expands user breakpoint ID expressions, ranges, current-stop shorthand, wildcard locations, and breakpoint names into canonical arguments.

## Important APIs and Data Structures

- `BreakpointIDList` stores `std::vector<BreakpointID> m_breakpoint_ids`.
- Container APIs include `GetSize()`, `GetBreakpointIDAtIndex()`, `RemoveBreakpointIDAtIndex()`, `Clear()`, `AddBreakpointID()`, and `Contains()`.
- `FindAndReplaceIDRanges()` expands command arguments using `ExecutionContext`, `Target`, current `Thread`, `StopInfo`, `BreakpointList`, and `BreakpointName::Permissions`.
- `SplitIDRangeExpression()` recognizes embedded range expressions using `BreakpointID::GetRangeSpecifiers()`.

## Control Flow

The expansion pass walks the original argument list. A single `.` expands to breakpoint locations for the current breakpoint stop. Location IDs can be rejected when `allow_locations` is false. Embedded or three-token ranges are validated against the target's breakpoint list, then expanded into canonical IDs. `id.*` expands all locations under one breakpoint. Valid breakpoint names are collected and later expanded to matching breakpoint IDs after permission filtering.

## Dependencies

The file depends on breakpoint/location classes, `ExecutionContext`, `Target`, `Thread`, `StopInfo`, `Args`, `StreamString`, `BreakpointName`, LLVM string/error helpers, and LLDB stop reason data conventions.

## Integration Points

This code is used by command implementations that accept breakpoint identifiers. It integrates command-line syntax with target breakpoint state, current stop information, breakpoint names, and permission checks.

## Risks

Range expansion must reject cross-breakpoint location ranges and invalid IDs to avoid acting on unintended breakpoints. The current-stop shorthand assumes breakpoint stop reason data is stored as breakpoint/location ID pairs. Name expansion appends matches after the argument pass, so duplicates and ordering can affect command behavior.

## Test/Build Signals

Build signals include command/interpreter compilation with breakpoint and target headers. Runtime signals include command tests for `1`, `1.2`, `1-3`, `1 to 3`, `1.1-1.4`, `id.*`, `.`, invalid ranges, `allow_locations=false`, and named breakpoint permission filtering.
