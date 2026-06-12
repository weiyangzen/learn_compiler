# Research: sources/llvm-project/lldb/source/Commands/CommandObjectBreakpointCommand.cpp

## Purpose

`CommandObjectBreakpointCommand.cpp` implements the `breakpoint command` sub-tree. These commands attach, remove, and inspect callbacks that run when a breakpoint or breakpoint location is hit. The file supports plain LLDB command lists, one-line callbacks, interactive multiline input, script-language callbacks, and named Python/Lua function callbacks with structured extra arguments.

This file is focused on breakpoint action payloads, not breakpoint resolver creation or lifecycle. It relies on the ID validation helpers from `CommandObjectBreakpoint.cpp` and stores callbacks in `BreakpointOptions` for whole breakpoints or individual locations.

## Important APIs/Data Structures

- `CommandObjectBreakpointCommand` derives from `CommandObjectMultiword` and registers the `add`, `delete`, and `list` subcommands.
- `CommandObjectBreakpointCommandAdd` derives from both `CommandObjectParsed` and `IOHandlerDelegateMultiline`. It parses action options, collects multiline command input when needed, and sets callback data on selected `BreakpointOptions`.
- `CommandObjectBreakpointCommandAdd::CommandOptions` tracks `--one-liner`, script language, stop-on-error, and dummy-target selection.
- `OptionGroupPythonClassWithDict m_func_options` supports function callback syntax and key/value structured data for extra callback arguments.
- `m_bp_options_vec` stores references to selected breakpoint or location `BreakpointOptions` while interactive IO collection is in progress.
- `CommandObjectBreakpointCommandDelete` clears callbacks from selected breakpoints or locations.
- `CommandObjectBreakpointCommandList` prints callback baton descriptions for selected breakpoints or locations.
- `BreakpointOptions::CommandData` stores user command source and stop-on-error behavior for command-list callbacks.

## Control Flow

The multiword constructor creates and loads `breakpoint command add`, `delete`, and `list`, then sets each canonical command name.

`breakpoint command add` first parses options from `CommandOptions.inc`. If a named callback function is supplied through `OptionGroupPythonClassWithDict`, it forces script-language mode and defaults to the debugger's configured script language when the user did not specify one. `DoExecute()` selects the dummy or real target, rejects empty breakpoint lists, validates breakpoint/location arguments through `CommandObjectMultiwordBreakpoint::VerifyBreakpointOrLocationIDs()`, then gathers references to either whole-breakpoint options or location options.

Callback installation then splits by mode. In script-language mode, the command obtains a `ScriptInterpreter` from the debugger. A one-liner is passed to `ScriptInterpreter::SetBreakpointCommandCallback()`, a named function is passed to `SetBreakpointCommandCallbackFunction()` with structured data, and interactive script input is delegated to `ScriptInterpreter::CollectDataForBreakpointCommandCallback()`. In non-script mode, a one-liner creates `BreakpointOptions::CommandData` directly, while interactive multiline input uses `CommandInterpreter::GetLLDBCommandsFromIOHandler()` with this command object as the multiline delegate.

Interactive non-script input is completed through `IOHandlerInputComplete()`. The collected text is split into lines and installed as command data on every referenced `BreakpointOptions`. The command returns `eReturnStatusStarted` while waiting for the IO handler and lets the handler complete the work later.

`breakpoint command delete` validates explicit breakpoint/location arguments and clears callbacks by calling `Breakpoint::ClearCallback()` or `BreakpointLocation::ClearCallback()`. `breakpoint command list` validates IDs, finds an optional location, selects the callback baton from the location options or whole breakpoint options, and prints the baton's full description; if no baton exists, it reports that no associated command is present.

## Dependencies

- Local headers: `CommandObjectBreakpointCommand.h` for the multiword declaration and `CommandObjectBreakpoint.h` for shared ID validation.
- Breakpoint classes: `Breakpoint`, `BreakpointIDList`, `BreakpointLocation`, `BreakpointOptions`, and callback baton accessors.
- Interpreter infrastructure: `CommandObjectParsed`, `CommandObjectMultiword`, `CommandInterpreter`, `CommandReturnObject`, `OptionGroup`, `OptionGroupOptions`, `OptionGroupPythonClassWithDict`, generated `CommandOptions.inc`, and `OptionArgParser`.
- IO/script infrastructure: `IOHandler`, `IOHandlerDelegateMultiline`, `ScriptInterpreter`, debugger script-language selection, and structured data passed through the Python-class option group.
- Target state: `Target`, `BreakpointList`, dummy target support, and execution context used by ID verification.

## Integration Points

- `CommandObjectBreakpoint.cpp` installs this subtree under top-level `breakpoint command`.
- Callback storage integrates with `BreakpointOptions`; the actual stop-time invocation is handled by LLDB's breakpoint machinery outside this file.
- Script callback installation delegates to the active `ScriptInterpreter`, so Python/Lua callback behavior and syntax checking live in script plugins rather than the command object.
- Interactive command collection uses the command interpreter's IO-handler pipeline, allowing user-entered multiline commands to be gathered asynchronously.
- Dummy-target support lets users attach command payloads to breakpoints stored for future concrete targets.

## Risks

- `m_bp_options_vec` is an instance variable because IO collection may outlive `DoExecute()`. The source comment notes this would not be safe for concurrent invocations in the same interpreter; LLDB currently avoids that broader concurrency model.
- Script and non-script paths have different validation timing. Script interpreters may report syntax or callback-generation errors immediately, while plain debugger commands may fail later when the breakpoint is hit.
- `breakpoint command add` uses `listPerm` for ID/name verification because it needs to find breakpoint options, not delete or disable them. Permission changes in breakpoint names could affect which named breakpoints can receive commands.
- `delete` and `list` require explicit IDs, while `add` can fall back to the last-created breakpoint via shared validation. Tests should lock down that UX difference.
- Function callback mode requires a script interpreter and a module-qualified function name. Errors from missing interpreters, bad names, or malformed structured data propagate through `Status` from the script layer.
- Listing depends on callback baton descriptions; custom callback implementations with poor `GetDescription()` output can make command output sparse or misleading.

## Test/Build Signals

- Build coverage requires generated option tables for `LLDB_OPTIONS_breakpoint_command_add` and `LLDB_OPTIONS_breakpoint_command_delete`.
- Command tests should cover adding one-line LLDB commands, interactive multiline command lists, Python/Lua one-liners, named script functions with extra args, and dummy-target callback installation.
- Location-specific tests should attach, list, and delete commands on `breakpoint.location` IDs independently from whole-breakpoint callbacks.
- Negative tests should cover no breakpoints, missing explicit ID for delete/list, invalid IDs/locations, invalid stop-on-error booleans, unavailable script interpreters, and script callback setup errors.
- Behavioral stop-time tests should verify `stop_on_error` handling and that script callbacks returning false can suppress stopping when supported by the script callback contract.
