# Research: sources/llvm-project/lldb/source/Commands/CommandObjectScripting.cpp

## Purpose
This file implements LLDB's `scripting` command family. It can run code in the selected script interpreter or interactive scripting loop, and it can list registered scripted extension templates.

## Important APIs/data structures
- `CommandObjectScriptingRun` derives from `CommandObjectRaw` so script text can be passed without normal argument splitting.
- `OptionsWithRaw` separates `--language` options from raw script code.
- `ScriptInterpreter` executes one-line snippets or an interpreter loop.
- `DataVisualization::ForceUpdate` refreshes formatters after script execution.
- `CommandObjectScriptingExtensionList` lists plugin-provided scripted interfaces using `PluginManager`.
- `ScriptedInterfaceUsages` dumps API and command-interpreter usage examples.

## Control flow
`scripting run` optionally parses a raw-option prefix, chooses the requested language or the debugger's configured script language, rejects `none`, fetches the script interpreter, forces data-visualization update, and either enters the interactive interpreter when no code is supplied or executes one line and sets status from the interpreter result.

`scripting extension list` chooses a script language, iterates registered scripted interfaces, filters by language, and prints name, language, description, and usage blocks. The nested `scripting extension` multiword command registers `list`; the top-level `scripting` command registers `run` and `extension`.

## Dependencies
The implementation depends on debugger and command infrastructure, plugin manager, data formatters, script interpreter interfaces, scripted interface usage metadata, option parsing, and generated option tables.

## Integration points
This file is the CLI bridge from LLDB commands to configured script runtimes and plugin-registered scripted interfaces. It interacts with debugger-wide script language settings and data-formatter state.

## Risks
Raw command parsing must preserve script text exactly after options. Running script code can mutate LLDB settings, formatters, and command state. Listing extensions filters by language; the default language value must match plugin registration expectations. If scripting is disabled or no interpreter exists, the command must fail cleanly.

## Test/build signals
Tests should cover `scripting run` with explicit and default languages, `script-lang none`, missing interpreter behavior, one-line success/failure statuses, raw `--` handling, interactive loop invocation, formatter refresh side effects, and extension listing for languages with and without registered templates.
