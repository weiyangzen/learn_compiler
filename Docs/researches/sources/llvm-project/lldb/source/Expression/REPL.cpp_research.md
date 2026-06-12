# Research: sources/llvm-project/lldb/source/Expression/REPL.cpp

## Purpose

`REPL.cpp` implements LLDB's language REPL shell around expression evaluation. It owns the editline IO handler behavior, routes colon-prefixed LLDB commands, evaluates code snippets, persists REPL source text, prints results, and manages dedicated REPL mode.

## Important APIs and Data Structures

- `REPL::Create()` dispatches to language-specific REPL plugins via `PluginManager`.
- `GetIOHandler()` creates an `IOHandlerEditline` with REPL prompts, multiline input, completions, and interrupt behavior.
- IO callbacks include `IOHandlerActivated()`, `IOHandlerIsInputComplete()`, `IOHandlerInputComplete()`, `IOHandlerComplete()`, indentation helpers, command-prefix helpers, and control-sequence handling.
- `RunLoop()` initializes the REPL, starts the IO handler, manages dedicated REPL mode, and restores source-manager defaults.

## Control Flow

Activation verifies that a target process is running. Input completion treats a leading `:` as a single-line LLDB command; otherwise it asks the language-specific `SourceIsComplete()`. Complete input is either an LLDB command, a switch back to the command interpreter, a file include using leading `<`, or expression source. Expression input may unwind an innermost expression in dedicated mode, then calls `UserExpression::Evaluate()` with REPL options such as persistent memory, dynamic values, generated debug info, source path/line mapping, colorized errors, and language selection.

After evaluation, `OnExpressionEvaluated()` gives subclasses a hook. Successful result value objects and newly-created persistent variables are printed. Errors, interruptions, breakpoints, timeouts, and unavailable results are rendered to the REPL streams. Accepted code is appended to `m_code`, written to the temporary REPL source file, and installed as the target source-manager default.

## Dependencies

The file depends on `Target`, `Debugger`, `CommandInterpreter`, `IOHandlerEditline`, `UserExpression`, `PersistentExpressionState`, `ExpressionVariable`, `HostInfo`, `FileSystem`, `SourceManager`, stream wrappers, ANSI terminal helpers, and language-specific virtual REPL hooks.

## Integration Points

The REPL is registered by language plugins and runs on top of LLDB's debugger IO-handler stack. It uses normal LLDB expression evaluation, persistent variables, source-manager support files, command interpreter completion/execution, and process/thread/frame execution context selection. In dedicated mode it overrides `quit` to destroy the process and clear IO handlers.

## Risks

The REPL assumes a live process and selected thread/frame when evaluating code. File inclusion trusts a literal path after `<` but bounds file size to the destination string capacity. Error handling must decide whether failed code should be appended to the REPL source transcript. Dedicated mode manipulates IO-handler threading and process lifetime, so quit and breakpoint transitions must keep the debugger stack coherent.

## Test/Build Signals

Build signals include libedit-enabled and non-libedit builds, plugin callback registration, and command interpreter API compatibility. Runtime signals include REPL startup with and without a live process, multiline completion, colon command execution and completion, file input, expression result printing, persistent declaration printing, breakpoint/interruption handoff to the command interpreter, source-file transcript updates, and dedicated `--repl` quit behavior.
