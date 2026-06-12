# Research: sources/llvm-project/lldb/include/lldb/Core/IOHandler.h

## Purpose
`IOHandler.h` defines LLDB's interactive input/output handling abstraction. It covers base handler lifecycle, delegate callbacks, editline-backed command input, confirmation prompts, multiline input, and a stack of active handlers.

## Important APIs/Data Structures
`IOHandler` stores debugger, input/output/error streams, flags, handler type, user data, active/done state, and a popped predicate. It declares `Run`, `Cancel`, `Interrupt`, and `GotEOF`. `IOHandlerDelegate` supplies completion, suggestions, indentation, input-complete, interrupt, and control-sequence hooks. `IOHandlerEditline` wraps libedit when enabled. `IOHandlerConfirm` implements yes/no prompts. `IOHandlerStack` is a mutex-protected vector of `IOHandlerSP`.

## Control Flow
Debugger code pushes a handler onto `IOHandlerStack`, activates it, and lets it run until done, canceled, interrupted, EOF, or popped. Delegates receive line/multiline input and decide completion. The stack maintains a raw `m_top` cache for quick top checks and routes async output/control-sequence queries to the active handler.

## Dependencies
The header depends on debugger/file stream typedefs, `CompletionRequest`, `Flags`, `Predicate`, `Stream`, `StringList`, optional `Editline`, and LLVM `StringRef`.

## Integration Points
Command interpreter, REPLs, expression input, process I/O, scripting consoles, confirmations, and curses UI all share this stack model.

## Risks
Handler lifetime and `m_top` must remain synchronized with stack operations. Some features depend on `LLDB_ENABLE_LIBEDIT`. Delegates control when multiline input terminates, so incorrect implementations can trap users in input mode.

## Test/Build Signals
Tests should cover push/pop/wait, interrupt handling, async printing, confirmation defaults, multiline terminators, completion callbacks, and builds with libedit enabled and disabled.
