# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/breakpoint.py

## Purpose
This file wraps the Windows dbgeng `IDebugBreakpoint2` COM interface enough for Dexter to set, enable, disable, offset, and remove code breakpoints.

## Important APIs/Data Structures
`BreakpointTypes` and `BreakpointFlags` mirror dbgeng constants. `DebugBreakpoint2IID`, `DebugBreakpoint2`, and `DebugBreakpoint2Vtbl` define the ctypes COM interface shape. `Breakpoint` wraps a COM pointer and exposes `SetFlags`, `SetOffset`, `RemoveFlags`, and `die`.

## Control Flow
`Control.AddBreakpoint2` creates a COM breakpoint pointer and wraps it in `Breakpoint`. Wrapper methods dispatch through the vtable and call `aborter` to turn HRESULT failures into Python exceptions. `die()` clears local references after removal.

## Dependencies
It depends on `ctypes`, `enum`, `functools.partial`, and local `utils` for `IID`, pointer aliases, constants, and `aborter`.

## Integration Points
`control.py` imports this file to create and remove breakpoints. `dbgeng.py` uses `BreakpointFlags` while clearing stored breakpoints.

## Risks
ctypes vtable layout must exactly match the COM interface; a wrong slot or signature can crash Python. Lifetime management is manual and minimal.

## Test/Build Signals
Windows-only signal is successful creation of a breakpoint through `Control.AddBreakpoint2`, offset assignment, enable/disable flag changes, and removal without HRESULT errors.
