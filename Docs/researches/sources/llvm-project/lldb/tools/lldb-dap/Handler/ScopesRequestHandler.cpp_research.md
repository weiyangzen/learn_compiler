# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ScopesRequestHandler.cpp

## Purpose
Implements DAP `scopes`, returning variable scopes for a stack frame and synchronizing LLDB's selected frame.

## Important APIs/data structures
Uses `ScopesArguments`, `ScopesResponseBody`, `SBFrame`, and `VariableReferenceStorage::Insert`.

## Control flow
Resolves the frame ID. If valid, selects the frame's thread and frame in LLDB so debug-console commands run in the UI-selected context. It then inserts frame scopes into reference storage and returns them.

## Dependencies
Depends on `DAP`, request framework, and `Variables.h`.

## Integration points
Feeds variables requests through reference storage and aligns REPL command context with stack-frame selection.

## Risks
Changing LLDB's selected thread/frame as a side effect can affect subsequent command evaluation. Invalid frames produce whatever scope insertion returns for an invalid frame.

## Test/build signals
Tests should cover local/global/register scopes, invalid frame IDs, selected thread/frame synchronization, and variable expansion after scope creation.
