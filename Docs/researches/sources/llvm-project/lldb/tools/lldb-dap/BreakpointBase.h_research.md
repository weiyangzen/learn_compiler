# Research: sources/llvm-project/lldb/tools/lldb-dap/BreakpointBase.h

## Purpose

`BreakpointBase.h` declares the abstract base class for lldb-dap breakpoint wrappers and the shared DAP breakpoint label.

## Important APIs and Data Structures

- Pure virtual methods: `SetCondition`, `SetHitCondition`, and `ToProtocolBreakpoint`.
- `UpdateBreakpoint` applies changed condition/hit-condition state.
- `kDAPBreakpointLabel = "dap"` marks LLDB breakpoints owned by the DAP adapter.
- Protected state stores `DAP &m_dap`, `m_condition`, and `m_hit_condition`.

## Control Flow

Derived classes initialize from DAP request fields, create or hold specific LLDB breakpoint objects, and use the base update method to apply request changes.

## Dependencies

Depends on `DAPForward.h`, DAP protocol type declarations, and STL optional/string.

## Integration Points

Central to breakpoint ownership filtering in lldb-dap: manually created LLDB breakpoints lack the DAP label and should not generate confusing client updates.

## Risks

The base class requires a live `DAP` reference for its lifetime. The label is a string convention shared with event-handling code, so changing it requires coordinated updates.

## Test and Build Signals

Build signals include all concrete breakpoint classes implementing the pure virtual API. Runtime signals include correct update behavior and filtering of non-DAP breakpoints.
