# Research: sources/llvm-project/lldb/tools/lldb-dap/Watchpoint.h

## Purpose

`Watchpoint.h` declares the lldb-dap `Watchpoint` class, the adapter-side representation of a DAP data breakpoint implemented with an LLDB `SBWatchpoint`.

## Important APIs and Data Structures

- The request constructor accepts a `protocol::DataBreakpoint`; the second constructor wraps an existing `SBWatchpoint`.
- `SetCondition` and `SetHitCondition` override `BreakpointBase` hooks for watchpoint-specific LLDB APIs.
- `ToProtocolBreakpoint` converts the watchpoint creation state to a DAP `Breakpoint`.
- `SetWatchpoint` creates the underlying watchpoint on the current target.
- Members include `m_addr`, `m_size`, `m_options`, `m_wp`, and `m_error`.

## Control Flow

The class lifecycle is parse request data, configure options, create the LLDB watchpoint, apply optional condition and hit count, then return protocol status to the client. Existing watchpoints can be wrapped for event or response conversion.

## Dependencies

The header depends on `BreakpointBase.h`, `DAPForward.h`, protocol types, LLDB `SBError`, `SBWatchpoint`, `SBWatchpointOptions`, LLDB scalar types, and standard size types.

## Integration Points

`Watchpoint` integrates DAP data breakpoint requests with LLDB target watchpoint APIs. It also integrates with shared breakpoint base behavior for condition strings and with protocol utility ID masking for client-visible IDs.

## Risks

The address and size members must be initialized correctly by constructors before `SetWatchpoint`. The DAP-facing ID differs from LLDB's raw watchpoint ID because of masking, so all reverse lookup code must apply the same convention. Watchpoint support depends on target architecture and hardware resources, so creation can fail even for valid requests.

## Test and Build Signals

Signals include successful compilation against LLDB watchpoint APIs, data breakpoint responses with verified or error states, condition/hit-condition propagation, and correct watchpoint hit behavior in lldb-dap integration tests.
