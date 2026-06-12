# Research: sources/llvm-project/lldb/tools/lldb-server/SystemInitializerLLGS.h

## Purpose
This header declares the LLGS-specific system initializer used by `lldb-server`.

## Important APIs/Data Structures
The class `SystemInitializerLLGS` derives from `lldb_private::SystemInitializerCommon` and overrides `Initialize` and `Terminate`.

## Control Flow
The server runtime constructs this initializer and passes it to `SystemLifetimeManager`, which calls the overrides around subcommand execution.

## Dependencies
It depends on LLDB initialization headers and LLVM error support through the base class declarations.

## Integration Points
It is included by `lldb-server.cpp` and implemented by `SystemInitializerLLGS.cpp`.

## Risks
The class intentionally exposes only common/server initialization; adding full debugger initialization here would increase server footprint and plugin side effects.

## Test/Build Signals
Signals are successful compilation and clean initialize/terminate cycles when running `lldb-server gdbserver`, `platform`, and `version` modes.
