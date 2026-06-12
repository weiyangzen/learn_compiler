# Research: sources/llvm-project/lldb/include/lldb/Host/Editline.h

## Purpose
Declares LLDB's wrapper around libedit for single-line and multi-line command editing, completion, autosuggestion, prompts, history, and terminal redraw behavior.

## Important APIs/Data Structures
`Editline`, `EditlineHistory`, callback aliases for completion/suggestions/indentation/redraw, `EditorStatus`, `CursorLocation`, and `HistoryOperation`. Methods cover prompts, `GetLine`, `GetLines`, input buffers, cursor movement, display, history recall, command callbacks, and libedit static adapters.

## Control Flow
The wrapper owns libedit state, prompt strings, streams, input buffers, and callbacks. `GetLine`/`GetLines` drive edit sessions; libedit calls static callback adapters that recover the `Editline` instance and dispatch command, prompt, completion, and character-handling logic. Multi-line sessions repeatedly check completeness and indentation before returning.

## Dependencies
Depends on generated `Config.h`, `StreamFile`, `ConnectionFileDescriptor`, completion/string/file utilities, predicates, LLVM unique functions, and optionally `histedit.h` based on platform macros.

## Integration Points
Used by interactive IO handlers and REPL-like flows to provide command-line editing tied to LLDB streams and completion requests.

## Risks
The header documents known libedit defects around redraw, ANSI prompts, escape sequences, and composed characters. Wide-character configuration changes callback ABI assumptions. Cursor positioning and prompt-width accounting can break with color escape prefixes/suffixes.

## Test/Build Signals
Build signals include successful compilation with/without wchar editline paths. Tests should exercise multi-line editing, completion display, autosuggestion acceptance, interrupt/cancel, history navigation, ANSI prompt width, and terminal resize refresh.
