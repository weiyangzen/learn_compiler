# Research: sources/llvm-project/lldb/include/lldb/Core/IOHandlerCursesGUI.h

## Purpose
`IOHandlerCursesGUI.h` declares an `IOHandler` implementation for LLDB's curses-based graphical terminal interface.

## Important APIs/Data Structures
`IOHandlerCursesGUI` derives from `IOHandler` and overrides `Run`, `Cancel`, `Interrupt`, `GotEOF`, `Activate`, `Deactivate`, and `TerminalSizeChanged`. It owns a `std::unique_ptr<curses::Application>` named `m_app_up`.

## Control Flow
The debugger pushes this handler onto the `IOHandlerStack` when entering the curses UI. Activation initializes or resumes the curses application, `Run` drives the UI event loop, terminal-size changes are forwarded, and cancellation/EOF/interrupt paths leave or stop the UI.

## Dependencies
The header depends on `IOHandler.h` and forward-declares `lldb_private::curses::Application`.

## Integration Points
This class plugs the curses frontend into the same handler stack used by command, REPL, process I/O, and scripting input. It is the bridge between debugger I/O ownership and the curses application object.

## Risks
Curses state is terminal-global and sensitive to activation/deactivation order. Terminal resize and interrupt behavior must preserve the stack's active/done semantics or the debugger can return to a broken terminal state.

## Test/Build Signals
Build signals include curses availability and correct inclusion of the concrete curses application implementation. Tests should at least exercise construction, stack activation/deactivation, interrupt/EOF behavior, and terminal resize forwarding in environments where curses UI tests are enabled.
