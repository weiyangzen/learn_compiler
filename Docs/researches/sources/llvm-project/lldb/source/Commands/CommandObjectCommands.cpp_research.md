# Research: sources/llvm-project/lldb/source/Commands/CommandObjectCommands.cpp

## Purpose
This file implements LLDB's top-level `command` command family. It wires subcommands for sourcing command files, creating/removing aliases, creating regex commands, importing and adding scripted commands, deleting scripted commands, and adding/removing user multiword command containers.

## Important APIs/Data Structures
Key command classes include `CommandObjectCommandsSource`, `CommandObjectCommandsAlias`, `CommandObjectCommandsUnalias`, `CommandObjectCommandsDelete`, `CommandObjectCommandsAddRegex`, `CommandObjectPythonFunction`, `CommandObjectScriptingObjectRaw`, `CommandObjectScriptingObjectParsed`, `CommandObjectCommandsScriptImport`, `CommandObjectCommandsScriptAdd`, `CommandObjectCommandsScriptList`, `CommandObjectCommandsScriptClear`, `CommandObjectCommandsScriptDelete`, `CommandObjectMultiwordCommandsScript`, `CommandObjectCommandsContainerAdd`, `CommandObjectCommandsContainerDelete`, `CommandObjectCommandContainer`, and `CommandObjectMultiwordCommands`.

The file uses generated option tables from `CommandOptions.inc` through `LLDB_OPTIONS_source`, `LLDB_OPTIONS_alias`, `LLDB_OPTIONS_regex`, `LLDB_OPTIONS_script_import`, `LLDB_OPTIONS_script_add`, and `LLDB_OPTIONS_container_add`. Scripted parsed commands dynamically construct `OptionDefinition` arrays from `StructuredData::Dictionary` data supplied by `ScriptInterpreter`; option strings are stabilized through a static `std::unordered_set<std::string>` because option definitions store C string pointers.

## Control Flow
`CommandObjectMultiwordCommands` registers the visible `command` subcommands in its constructor. Each subcommand validates arguments, updates `CommandReturnObject`, and delegates mutations to `CommandInterpreter`.

`command source` resolves a single command file, optionally relative to the active command file, builds `CommandInterpreterRunOptions`, then calls `HandleCommandsFromFile`. `command alias` parses options separately from the raw aliased command, rejects aliases that overwrite permanent commands or user containers, resolves raw versus parsed command targets, then calls `AddAlias`. `command regex` either accepts sed-style substitutions on the command line or starts a multiline `IOHandlerEditline`; once substitutions are valid, it publishes a `CommandObjectRegexCommand`.

The scripted command path has two forms. Function-based commands use `CommandObjectPythonFunction` and call `RunScriptBasedCommand`. Object-based raw commands use `CommandObjectScriptingObjectRaw`; parsed object commands use `CommandObjectScriptingObjectParsed`, which builds options and arguments from script-provided metadata and routes execution through `RunScriptBasedParsedCommand`.

## Dependencies
The implementation depends heavily on `CommandInterpreter`, `CommandObject`, `CommandObjectMultiword`, `CommandReturnObject`, `Options`, `Args`, `IOHandler`, `ScriptInterpreter`, `StructuredData`, `CommandCompletions`, and `CommandObjectRegexCommand`. It also uses `FileSpec`/`FileSystem` for command files and module import path handling.

## Integration Points
This is the registration point for the `command` tree used by the interactive interpreter. It mutates the interpreter's command maps via `AddCommand`, `AddAlias`, `RemoveAlias`, `RemoveCommand`, `AddUserCommand`, `RemoveUser`, `RemoveAllUser`, `LoadUserSubcommand`, and `RemoveUserSubcommand`. Scripted commands integrate with Python through the debugger's `ScriptInterpreter`, and command containers integrate with completion through `CompleteModifiableCmdPathArgs`.

## Risks
Several operations store command state across asynchronous IO handler callbacks, especially regex creation and inline Python command creation. Recursive script imports explicitly clear `m_exe_ctx`, which signals a known fragility around recursive command invocation state. Dynamic parsed-command option definitions must keep backing strings alive; changing storage lifetimes could leave dangling pointers in `OptionDefinition`. Alias parsing has distinct raw and parsed paths, so regressions can affect only raw commands or only normal commands.

## Test/Build Signals
Build coverage depends on generated `CommandOptions.inc` entries matching the `LLDB_OPTIONS_*` names used here. Runtime tests should exercise command sourcing with stop/silent flags, aliases of raw and parsed commands, regex substitution errors, script import relative paths, inline Python command creation, object-based raw and parsed scripted commands, command completion, and user container add/delete behavior.
