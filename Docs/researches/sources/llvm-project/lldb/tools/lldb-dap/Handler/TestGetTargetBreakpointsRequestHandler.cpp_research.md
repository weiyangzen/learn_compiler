# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/TestGetTargetBreakpointsRequestHandler.cpp

## Purpose
This test-only handler exposes the current target breakpoints as DAP breakpoint objects. It supports adapter tests that need to inspect the LLDB target's breakpoint state through a request.

## Important APIs/Data Structures
- `TestGetTargetBreakpointsRequestHandler::Run` returns `TestGetTargetBreakpointsResponseBody`.
- `dap.target.GetNumBreakpoints()` and `dap.target.GetBreakpointAtIndex()` enumerate LLDB breakpoints.
- `Breakpoint(dap, bp).ToProtocolBreakpoint()` wraps each LLDB breakpoint for protocol output.

## Control Flow
The handler iterates over every breakpoint index in the target, converts each `SBBreakpoint` to the adapter's `Breakpoint` wrapper, appends its protocol representation, and returns the vector in the response body.

## Dependencies
The file depends on `DAP.h`, `Breakpoint.h`, protocol request definitions, and the handler declaration. It relies on LLDB target breakpoint enumeration.

## Integration Points
This request is not part of the public DAP surface; it is an lldb-dap testing utility. It integrates with tests that need to compare adapter-maintained breakpoints with target state after request handlers run.

## Risks
The conversion reflects current `Breakpoint` wrapper behavior, so tests using it may miss bugs shared by both production conversion and this inspection path. It reports all target breakpoints, including any internal or non-DAP-created breakpoints unless filtered by the wrapper.

## Test/Build Signals
The file itself is a test support signal. Build coverage requires `Breakpoint` construction from an existing `SBBreakpoint` and protocol serialization for the response body.
