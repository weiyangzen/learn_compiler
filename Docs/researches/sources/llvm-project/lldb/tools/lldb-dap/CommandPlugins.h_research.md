# Research: sources/llvm-project/lldb/tools/lldb-dap/CommandPlugins.h

## Purpose

`CommandPlugins.h` declares lldb-dap LLDB command plugin classes.

## Important APIs and Data Structures

- `StartDebuggingCommand`, `ReplModeCommand`, and `SendEventCommand` derive from `lldb::SBCommandPluginInterface`.
- Each stores a `DAP &dap` reference and overrides `DoExecute`.

## Control Flow

Registration code constructs these command objects with the active DAP session. LLDB calls `DoExecute` when the corresponding command is used from the command interpreter.

## Dependencies

Depends on `DAP.h` and `lldb/API/SBCommandInterpreter.h`.

## Integration Points

Header boundary between lldb-dap command registration and the command implementations in `CommandPlugins.cpp`.

## Risks

Each plugin stores a non-owning DAP reference, so command lifetime must not exceed the session. Adding new command plugins requires consistent registration and ownership handling.

## Test and Build Signals

Build signals are successful command registration users compiling. Runtime signals are commands executing against the intended live DAP session.
