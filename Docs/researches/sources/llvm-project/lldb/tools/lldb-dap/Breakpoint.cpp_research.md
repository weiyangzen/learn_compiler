# Research: sources/llvm-project/lldb/tools/lldb-dap/Breakpoint.cpp

## Purpose

`Breakpoint.cpp` implements common lldb-dap breakpoint behavior over `lldb::SBBreakpoint`, including condition application, hit-condition conversion, protocol serialization, name matching, and DAP labeling.

## Important APIs and Data Structures

- `Breakpoint::SetCondition` calls `SBBreakpoint::SetCondition`.
- `SetHitCondition` parses a numeric hit condition and sets ignore count to hit count minus one.
- `ToProtocolBreakpoint` converts an LLDB breakpoint/location to a DAP `protocol::Breakpoint`.
- `MatchesName` wraps `SBBreakpoint::MatchesName`; `SetBreakpoint` labels and configures the breakpoint under the API mutex.
- Helper `GetPersistenceDataForSymbol` stores module path and symbol name for assembly breakpoints.

## Control Flow

Protocol conversion verifies the SB breakpoint, reports verification based on resolved locations, chooses the first resolved location or first location, records instruction reference, resolves source, fills line/column for source breakpoints, and for assembly sources computes symbol-relative line and stores persistence data in source adapter data. Setting a breakpoint adds the DAP label, condition, and hit condition while holding `DAP` API mutex.

## Dependencies

Depends on lldb-dap `DAP`, protocol types/utilities, LLDB SB breakpoint/address/module APIs, LLVM string conversion, and mutex support.

## Integration Points

Used by lldb-dap breakpoint request handlers and event logic to translate LLDB breakpoint state into DAP responses/events while filtering DAP-owned breakpoints through the `dap` label.

## Risks

Hit-condition parsing silently ignores non-integer expressions. `hitCount - 1` underflows if the parsed value is zero. DAP only receives one location even when LLDB has multiple, which is an intentional compatibility compromise but can hide locations.

## Test and Build Signals

Build signals are successful lldbDAP object compilation. Runtime/test signals include verified breakpoint responses, correct condition/hit behavior, assembly breakpoint persistence, source/line reporting, and no events for non-DAP breakpoints.
