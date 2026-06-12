# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/StoppointHitCounter.h

## Purpose
Defines a small checked counter for breakpoint and watchpoint hit counts.

## Important APIs/Data Structures
`StoppointHitCounter` stores `uint32_t m_hit_count`. APIs include `GetValue`, checked `Increment`, checked `Decrement`, and `Reset`.

## Control Flow
Stop-point owners increment the counter when a hit is accepted for accounting, decrement when undoing a speculative count, and reset on user request or list-wide reset.

## Dependencies
Depends on `<cstdint>`, `<limits>`, assertions, and `LLDBAssert`.

## Integration Points
Embedded in `Breakpoint`, `BreakpointLocation`, `StoppointSite`, and watchpoint-related classes through inheritance or direct fields.

## Risks
Counters assert on overflow/underflow but do not recover in release-like contexts beyond assertion behavior. Hit-count ownership must avoid double increments when multiple logical locations share one physical site.

## Test/Build Signals
Hit-count tests for breakpoints, locations, sites, and watchpoints validate expected increments, resets, and undo paths.
