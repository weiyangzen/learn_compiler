# Research: sources/llvm-project/lldb/source/Commands/CommandObjectBreakpointCommand.h

## Purpose

`CommandObjectBreakpointCommand.h` declares `CommandObjectBreakpointCommand`, the multiword command object behind `breakpoint command`. The command family manages commands or script callbacks that execute when selected breakpoints or breakpoint locations are hit.

Like the main breakpoint header, this file only exposes the command object type. The concrete `add`, `delete`, and `list` subcommands are private implementation details in `CommandObjectBreakpointCommand.cpp`.

## Important APIs/Data Structures

- `CommandObjectBreakpointCommand` derives from `CommandObjectMultiword`.
- `CommandObjectBreakpointCommand(CommandInterpreter &interpreter)` constructs the nested subcommand tree.
- `~CommandObjectBreakpointCommand() override` provides virtual cleanup.
- The declaration lives in `lldb_private`, matching LLDB command implementation conventions.

## Control Flow

The constructor is called by `CommandObjectMultiwordBreakpoint` when the top-level `breakpoint` command tree is built. The implementation creates subcommands for adding, deleting, and listing breakpoint commands, sets their canonical command names, and loads them under the `command` multiword node.

At runtime, the command interpreter dispatches `breakpoint command ...` invocations to this multiword object, which then dispatches to the concrete parsed subcommand selected by the user.

## Dependencies

- `lldb/Interpreter/CommandObjectMultiword.h` provides the base type and subcommand registration API.
- The constructor depends on `CommandInterpreter`, supplied by the command registration path.
- The implementation file depends on breakpoint, target, IO handler, script interpreter, option parser, and shared breakpoint ID validation infrastructure, but those are deliberately hidden from this header.

## Integration Points

- `CommandObjectBreakpoint.cpp` includes this header and installs `CommandObjectBreakpointCommand` as the `breakpoint command` subcommand.
- `CommandObjectBreakpointCommand.cpp` implements the class and uses `CommandObjectMultiwordBreakpoint` helpers from the main breakpoint command file to keep ID parsing consistent.
- The command family integrates with `BreakpointOptions` callback storage, so actions attached here are later invoked by the breakpoint stop machinery.

## Risks

- The header does not expose subcommand types, so external users can only instantiate the whole multiword group. That keeps the API narrow but means tests or extensions must go through command dispatch rather than direct subcommand construction.
- Any rename of this class or constructor signature must be mirrored in the top-level breakpoint command implementation that creates it.
- Because callback behavior is hidden behind the implementation, include-order or dependency mistakes tend to surface as build failures in the `.cpp` file rather than this header.

## Test/Build Signals

- Build success confirms the header and implementation agree on the constructor/destructor declarations and that `CommandObjectBreakpoint.cpp` can instantiate the class.
- Command-dispatch tests should verify `help breakpoint command`, `breakpoint command add`, `breakpoint command delete`, and `breakpoint command list` are registered beneath the top-level `breakpoint` command.
- Integration tests should verify callbacks attached through this command object are visible through `breakpoint command list` and removable through `breakpoint command delete`.
