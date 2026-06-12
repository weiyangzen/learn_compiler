# Research: sources/llvm-project/lldb/source/Core/Statusline.cpp

## Purpose

`Statusline.cpp` implements LLDB's terminal status line. It reserves the final terminal row as a status bar, formats debugger/process/frame context into that row, redraws on context or terminal-size changes, and restores normal scrolling when disabled.

## Important APIs and Data Structures

- `Statusline` stores a `Debugger` reference, terminal width/height, and cached `ExecutionContextRef`.
- `Enable()`, `Disable()`, and `TerminalSizeChanged()` manage scroll-region changes and redraws.
- `Draw()` writes ANSI save/restore cursor, row positioning, reverse video when colors are disabled, and width-normalized text.
- `UpdateScrollWindow()` handles enable, disable, and resize modes.
- `Redraw()` uses `FormatEntity` and the debugger's statusline format to produce display text.

## Control Flow

Enabling shrinks the terminal scroll region to all rows except the last and then redraws. Disabling restores the full scroll region and clears below the cursor to hide the old statusline. A resize updates cached dimensions, clears/redraws the screen, and resets the scroll region. `Redraw()` optionally updates the cached execution context, locks it, tries to get a stopped frame's `SymbolContext`, formats the configured statusline entity, and calls `Draw()`.

## Dependencies

The implementation depends on `Debugger`, `FormatEntity`, `StreamFile` locking, `CommandInterpreter` refresh hooks, `ExecutionContextRef`, `StoppedExecutionContext`, `StackFrame`, `SymbolContext`, `Process`, LLVM locale width trimming, and ANSI terminal helpers.

## Integration Points

The debugger terminal UI uses this class to keep process/frame state visible while command output scrolls above it. It integrates with debugger output streams, IO-handler refresh, terminal resize notification, stop-state context, and statusline format settings.

## Risks

ANSI scroll-region handling is terminal-sensitive, and resize handling currently clears the whole screen. Zero terminal dimensions would violate assertions. Stale cached execution contexts must tolerate processes that exited or unloaded frames. Width trimming must match visible terminal width when ANSI codes are present.

## Test/Build Signals

Build signals include Core and terminal UI compilation. Runtime signals include enabling/disabling statusline, terminal resize behavior, colored and non-colored output, stopped and running process redraws, cursor restoration after drawing, and no corruption of normal command output scrolling.
