# Research: sources/llvm-project/lldb/source/Commands/CommandObjectGUI.h

## Purpose
This header declares `CommandObjectGUI`, the parsed command object for LLDB's `gui` command.

## Important APIs/Data Structures
`CommandObjectGUI` derives from `CommandObjectParsed`. It exposes a constructor, overridden destructor, and protected `DoExecute`.

## Control Flow
The header defines the command interface only. Execution is implemented in the `.cpp` file and conditionally starts a curses IO handler or reports lack of support.

## Dependencies
The header includes `lldb/Interpreter/CommandObject.h`, which provides `CommandObjectParsed` and command execution interfaces.

## Integration Points
The command registry can include this header to instantiate the GUI command without depending on curses headers directly. Curses-specific details remain isolated in the implementation.

## Risks
The interface is intentionally minimal. Adding curses-specific types here would force non-curses builds and unrelated command code to depend on GUI implementation details.

## Test/Build Signals
Successful build confirms the declaration matches `CommandObjectGUI.cpp`. Runtime signal is `help gui` availability and correct error or GUI launch behavior depending on build and terminal state.
