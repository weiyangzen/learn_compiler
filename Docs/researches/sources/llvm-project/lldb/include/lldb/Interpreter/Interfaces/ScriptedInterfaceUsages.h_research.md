# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedInterfaceUsages.h

## Purpose
Declares metadata describing where scripted interfaces are usable from the command interpreter or SB API.

## Important APIs and Data Structures
`ScriptedInterfaceUsages` stores command-interpreter usage strings, SB API usage strings, a `UsageKind` enum, accessors, and `Dump`.

## Control Flow
Documentation or help code requests usages by kind and dumps the appropriate list to a stream.

## Dependencies
Depends on LLVM `StringRef`, vectors, and LLDB `Stream`.

## Integration Points
Integrated with help/diagnostic output for scripted plugin interfaces.

## Risks
Usage metadata can go stale as APIs evolve, causing user-facing guidance to drift from real command/API behavior.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
