# Research: sources/llvm-project/lldb/source/Commands/CommandObjectWatchpoint.h

## Purpose
Declares the public command object for LLDB's `watchpoint` multiword command and exposes the shared watchpoint ID parser used by subcommands.

## Important APIs/Data Structures
Defines `CommandObjectMultiwordWatchpoint`, derived from `CommandObjectMultiword`. Its key API is the constructor, virtual destructor, and static `VerifyWatchpointIDs(Target &, Args &, std::vector<uint32_t> &)`.

## Control Flow
The header only declares behavior. Construction and subcommand registration occur in `CommandObjectWatchpoint.cpp`; `VerifyWatchpointIDs` is called by watchpoint operation commands before they apply target mutations.

## Dependencies
Includes `CommandObjectMultiword.h` for command hierarchy support and `OptionGroupWatchpoint.h` because watchpoint-setting subcommands use watchpoint option groups in the implementation.

## Integration Points
Included by `CommandObjectWatchpoint.cpp` and `CommandObjectWatchpointCommand.cpp`. The class is the object that LLDB's command interpreter installs for the root `watchpoint` command.

## Risks
The shared static parser is part of the implicit contract for every command that accepts watchpoint IDs. Changes to its signature or parsing behavior affect `watchpoint list`, mutation commands, and watchpoint command management.

## Test/Build Signals
Compilation verifies the declaration matches the implementation. Command-level tests should exercise ID parsing through multiple subcommands rather than only through the helper directly.
