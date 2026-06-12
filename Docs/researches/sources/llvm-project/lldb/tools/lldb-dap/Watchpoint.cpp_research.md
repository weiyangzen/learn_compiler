# Research: sources/llvm-project/lldb/tools/lldb-dap/Watchpoint.cpp

## Purpose

`Watchpoint.cpp` implements lldb-dap data breakpoint support on top of LLDB watchpoints. It parses DAP data breakpoint IDs, configures read/write behavior, creates the watchpoint, and converts its status back to a DAP breakpoint response.

## Important APIs and Data Structures

- `Watchpoint::Watchpoint(DAP &, const protocol::DataBreakpoint &)` parses `dataId` into address and size and configures `SBWatchpointOptions`.
- `SetCondition` applies the condition string to the `SBWatchpoint`.
- `SetHitCondition` parses the hit condition as an integer and maps it to LLDB ignore count.
- `SetWatchpoint` calls `SBTarget::WatchpointCreateByAddress`.
- `ToProtocolBreakpoint` reports verified state, error message, and masked watchpoint ID.

## Control Flow

The constructor splits `dataId` at `'/'`, parses the address as hex and the size as decimal, then enables read and/or write watchpoint options from the requested access type. `SetWatchpoint` creates the LLDB watchpoint and applies condition and hit condition if present. Protocol conversion checks the stored `SBError`: failed or invalid creation yields an unverified breakpoint, while success yields a verified breakpoint with an ID offset by the watchpoint mask.

## Dependencies

The file depends on `Watchpoint.h`, `DAP.h`, protocol types, `ProtocolUtils.h`, LLDB target APIs and enumerations, and LLVM string parsing helpers.

## Integration Points

This class is used by DAP `setDataBreakpoints` handling after a `dataBreakpointInfo` response has encoded an address and size into `dataId`. It shares condition and hit-condition state with `BreakpointBase` and uses `ApplyWatchpointMask` so watchpoint IDs do not collide with normal LLDB breakpoint IDs in DAP responses.

## Risks

`dataId` parsing has no explicit validation of missing separator, malformed hex address, or malformed size; parse failures can leave address or size values in default or indeterminate member state unless initialized elsewhere. `SetHitCondition` subtracts one from `hitCount`, so a parsed value of zero would underflow before passing to LLDB. Access-type defaults treat absent or non-write as read-enabled and absent or non-read as write-enabled, effectively read/write when unspecified.

## Test and Build Signals

Signals include verified data breakpoints with masked IDs, unverified breakpoints carrying LLDB error messages, correct read/write/readWrite access behavior, condition and hit-count behavior, and robust handling of malformed or unsupported data breakpoint IDs.
