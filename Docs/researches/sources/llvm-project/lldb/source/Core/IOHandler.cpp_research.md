# Research: sources/llvm-project/lldb/source/Core/IOHandler.cpp

## Purpose
`IOHandler.cpp` implements LLDB's interactive and non-interactive input handling foundation. It manages handler-owned input/output/error streams, asynchronous printing, confirmation prompts, completion/suggestion delegation, optional libedit-backed line editing, fallback plain stream reading, multiline input collection, interrupts, EOF, and terminal refresh behavior.

## Important APIs/Data Structures
- `IOHandler` owns or adopts `FileSP` input plus lockable output/error streams, tracks active/done/popped state, exposes file descriptors, and provides base asynchronous printing.
- `IOHandlerStack::PrintAsync` forwards asynchronous output to the current top handler under a recursive mutex.
- `IOHandlerConfirm` specializes `IOHandlerEditline` for yes/no prompts with default responses and simple completion.
- `IOHandlerDelegate` supplies suggestion and completion behavior, routing LLDB command completion and expression completion to `CommandInterpreter`/`CommandCompletions`.
- `IOHandlerEditline` is the main line editor. When `LLDB_ENABLE_LIBEDIT` and terminal requirements are satisfied, it wraps `Editline`; otherwise it falls back to prompts plus `fgets` or byte reads.
- Local helpers `SplitLine` and `SplitLineEOF` split buffered text into logical input lines, including a final non-newline-terminated line at EOF.

## Control Flow
An `IOHandler` is constructed with explicit streams or adopts missing streams from the debugger's top IO handler. `SetPopped` broadcasts state changes, and `WaitForPop` blocks until the handler is removed. `PrintAsync` locks the chosen stream and writes bytes.

`IOHandlerEditline` construction optionally creates an `Editline` object only when input is a real terminal and output/error have `FILE *` streams. It wires callbacks for input completeness, completion, redraw, autosuggestions, and indentation repair. Activation and deactivation notify the delegate.

Line input prefers `Editline::GetLine` when available. The fallback path clears the output line, prints prompts for interactive input, drains any buffered complete line, then reads from either `File::Read` when no `FILE *` exists or `fgets` when one does. It handles EOF by returning the final non-whitespace buffered line and treats interrupted `fgets` as retryable. `GetLines` repeatedly calls `GetLine`, optionally printing base line numbers, appending lines until the delegate says input is complete. `Run` loops while active, dispatching completed or interrupted input to the delegate and setting done on EOF/failure.

## Dependencies
The implementation depends on LLDB Core `Debugger`, Host `File`, `StreamFile`, optional Host `Editline`, Interpreter `CommandInterpreter` and `CommandCompletions`, Utility `AnsiTerminal`, `Predicate`, `Status`, `StreamString`, and `StringList`. It uses LLVM `StringRef`, platform-specific Windows console APIs for prompt restoration, and compile-time `LLDB_ENABLE_LIBEDIT` feature guards.

## Integration Points
`IOHandler` instances are stacked by `Debugger`/`IOHandlerStack`, allowing nested command, confirmation, and multiline input modes. Delegates integrate command processing, expression input, indentation, completion, autosuggestion, interrupt handling, and activation lifecycle. Libedit integration provides terminal-native editing when available, while the fallback path supports redirected files, scripted input, and platforms/builds without libedit.

## Risks
- Behavior diverges between libedit and fallback paths, especially around current-line tracking, interruption, autosuggestion, indentation, and redraw.
- Fallback stream reading buffers partial lines; EOF handling intentionally drops all-whitespace trailing buffers, which may matter for whitespace-sensitive multiline input.
- Windows has special handling for interrupted `fgets` and prompt redraw; console-coordinate assumptions can be fragile.
- `PrintAsync` assumes the selected stream shared pointer is valid; callers should avoid async printing before streams are adopted.
- `GetLines` shadows the `interrupted` parameter with a local variable inside the loop, so callers should verify whether interrupt state propagation is intended for fallback multiline input.

## Test/Build Signals
Build signals include both libedit-enabled and libedit-disabled configurations, plus platform-specific Windows compilation. Runtime tests should cover interactive prompts, non-interactive file input, input without `FILE *`, EOF without trailing newline, multiline completion, confirmation defaults and explicit yes/no input, command/expression completions, autosuggestions, interrupts, async printing while editing, terminal-size changes, and behavior of `Run` when input is exhausted.
