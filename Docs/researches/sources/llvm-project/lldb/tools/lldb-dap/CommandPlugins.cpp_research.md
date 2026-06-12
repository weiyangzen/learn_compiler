# Research: sources/llvm-project/lldb/tools/lldb-dap/CommandPlugins.cpp

## Purpose

`CommandPlugins.cpp` implements custom LLDB command plugins exposed inside lldb-dap sessions for reverse debug starts, REPL mode control, and custom event sending.

## Important APIs and Data Structures

- `StartDebuggingCommand::DoExecute` parses `start-debugging <launch|attach> <configuration-json>` and sends a DAP reverse `startDebugging` request.
- `ReplModeCommand::DoExecute` reports or sets `dap.repl_mode` to `variable`, `command`, or `auto`.
- `SendEventCommand::DoExecute` sends custom DAP events, rejecting stateful internal event names and parsing an optional JSON body.

## Control Flow

Each command validates required arguments, parses JSON where needed, updates DAP session state or sends JSON/reverse requests through `DAP`, sets the LLDB command return status on success, and reports parse/usage errors through `SBCommandReturnObject` on failure.

## Dependencies

Depends on `CommandPlugins.h`, DAP session APIs, response handlers, JSON utilities, LLVM JSON parsing/formatting, and LLDB command return/status APIs.

## Integration Points

Commands are registered by lldb-dap setup code so users or scripts can control DAP-specific behavior from the LLDB command interpreter while a DAP session is active.

## Risks

Command argument parsing treats JSON configuration/body as a single command argument, so users must quote JSON correctly. `send-event` maintains a fixed denylist of internal events that must stay aligned with DAP protocol state handled elsewhere. Reverse request failures are delegated to `LogFailureResponseHandler` rather than synchronously surfaced.

## Test and Build Signals

Build signals include lldbDAP object compilation. Runtime/test signals include valid reverse `startDebugging` requests, REPL mode transitions and reporting, custom event JSON emission, and clear errors for malformed JSON or disallowed event names.
