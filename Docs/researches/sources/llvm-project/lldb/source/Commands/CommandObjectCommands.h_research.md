# Research: sources/llvm-project/lldb/source/Commands/CommandObjectCommands.h

## Purpose
This header declares `CommandObjectMultiwordCommands`, the public command object for LLDB's `command` multiword family. It exposes only construction and destruction because all concrete subcommands are private implementation details in the `.cpp` file.

## Important APIs/Data Structures
`CommandObjectMultiwordCommands` derives from `CommandObjectMultiword`. Its constructor accepts a `CommandInterpreter &`, allowing the implementation to register subcommands against the same interpreter. The destructor is virtual through the base class and overridden here.

## Control Flow
There is no executable control flow in the header beyond the class interface. The constructor implemented in `CommandObjectCommands.cpp` creates the `command` command and calls `LoadSubCommand` for `source`, `alias`, `unalias`, `delete`, `container`, `regex`, and `script`.

## Dependencies
The only direct include is `lldb/Interpreter/CommandObjectMultiword.h`. The declaration relies on the `lldb_private` namespace and forward availability of `CommandInterpreter` through included LLDB headers.

## Integration Points
This header is used by the command registration layer that needs to instantiate the top-level `command` family. It intentionally hides the many subcommand implementation classes, reducing compile-time coupling and keeping scripted-command machinery local to the implementation file.

## Risks
Because the header is minimal, most behavior changes are ABI/API surface changes: renaming the class, changing the constructor signature, or changing the base class would affect any code that registers LLDB commands. Adding implementation details here would increase dependencies for all includers.

## Test/Build Signals
Successful build requires this declaration to match the constructor/destructor definitions in `CommandObjectCommands.cpp`. Runtime signal comes from the `command` top-level command being present and showing its subcommands in `help command`.
