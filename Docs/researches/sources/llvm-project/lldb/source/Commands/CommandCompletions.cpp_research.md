# Research: sources/llvm-project/lldb/source/Commands/CommandCompletions.cpp

## Purpose
This file implements common LLDB command completion callbacks for files, modules, symbols, settings, plugins, architecture names, variables, registers, breakpoints, watchpoints, process data, threads, frames, stop hooks, type categories, and command paths.

## Important APIs/Data Structures
`CommandCompletions::InvokeCommonCompletionCallbacks` maps completion mask bits to callback functions through `CommonCompletionElement`. Local `Completer` subclasses implement source-file, symbol, and module searches using `SearchFilter`. `CompletionRequest` is the central output API, while `StringList`, `FileSpecList`, `RegularExpression`, and `StreamString` support matching and descriptions.

## Control Flow
The dispatcher iterates the common completion table while the request still accepts completions. Source, symbol, and module completions search target contexts through a provided or unconstrained search filter. Disk completion resolves tildes, chooses a directory and partial filename, iterates the virtual file system, filters directories when requested, and appends separators for partial directory completions. Other callbacks query debugger, target, platform, plugin manager, process, thread list, register context, breakpoint list, watchpoint list, or data-formatter categories. `CompleteModifiableCmdPathArgs` removes option arguments before completing command path elements.

## Dependencies
This file depends on `CommandInterpreter`, `CompletionRequest`, `SearchFilter`, `Module`, `CompileUnit`, `Variable`, `Language`, `RegisterContext`, `Thread`, `Process`, `PluginManager`, `DataVisualization`, `FileSystem`, LLVM path/filesystem utilities, and breakpoint/watchpoint APIs.

## Integration Points
Command option definitions use completion mask bits to reach these callbacks. The command interpreter uses these functions for interactive completion in the CLI and likely IDE-facing command flows.

## Risks
Some completions can be expensive: symbol/module/source searches traverse target data, frame completion dumps frames, and process completion queries platforms. Static caching of setting names can become stale if settings are added dynamically. Disk completion has careful path spelling versus canonical matching; regressions can affect tilde and separator behavior. Breakpoint completion locks the breakpoint list, so lock ordering matters.

## Test/Build Signals
This file builds into `lldbCommands`. Tests should cover each completion mask, max-completion limits, tilde expansion, directory-only completion, remote file completion, module path completion, anonymous-namespace symbol filtering, breakpoint/watchpoint descriptions, and command-path completion with interspersed options.
