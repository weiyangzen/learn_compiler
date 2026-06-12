# Research: sources/llvm-project/lldb/tools/lldb-dap/BreakpointBase.cpp

## Purpose

`BreakpointBase.cpp` implements shared condition storage and update logic for lldb-dap breakpoint types.

## Important APIs and Data Structures

- Constructor stores optional condition and hit-condition strings with empty defaults.
- `UpdateBreakpoint` compares request state and calls virtual setters only for changed values.

## Control Flow

When a DAP breakpoint request updates an existing breakpoint, `UpdateBreakpoint` mutates the cached condition strings and dispatches to subclass-specific LLDB setter implementations.

## Dependencies

Depends on `BreakpointBase.h` and the subclass implementations of `SetCondition` and `SetHitCondition`.

## Integration Points

Used by concrete breakpoint wrappers so source, function, instruction, and other breakpoint types share update semantics.

## Risks

Calling virtual setters after partially updating local state means a setter failure would leave cached state changed; current setters do not report errors. Empty strings represent absence, so explicit empty conditions cannot be distinguished from no condition.

## Test and Build Signals

Build signal is lldbDAP object compilation. Runtime signals include breakpoint update requests changing only necessary LLDB state and preserving unchanged conditions.
