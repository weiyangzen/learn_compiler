# Research: sources/llvm-project/lldb/tools/lldb-dap/Breakpoint.h

## Purpose

`Breakpoint.h` declares the lldb-dap concrete breakpoint wrapper around `lldb::SBBreakpoint`.

## Important APIs and Data Structures

- `Breakpoint` derives from `BreakpointBase`.
- Constructors accept request condition data or an existing `SBBreakpoint`.
- Public APIs expose ID, condition/hit-condition application, DAP protocol conversion, name matching, and final setup.
- Protected member `m_bp` stores the LLDB breakpoint.

## Control Flow

Handlers construct `Breakpoint` instances from DAP requests or existing LLDB breakpoints, then call `SetBreakpoint`, `UpdateBreakpoint`, or `ToProtocolBreakpoint` as session state changes.

## Dependencies

Depends on `BreakpointBase.h`, `DAPForward.h`, and LLDB `SBBreakpoint` API.

## Integration Points

Provides the common concrete base used by more specialized source/function/instruction breakpoint code in lldb-dap.

## Risks

The comment has a typo and the class relies on derived/request handlers to create a valid `m_bp` before protocol conversion. `GetID` on an invalid breakpoint depends on SB API behavior.

## Test and Build Signals

Build signal is inclusion by breakpoint-related lldb-dap sources. Runtime signals are stable IDs, labels, and protocol serialization for DAP breakpoints.
