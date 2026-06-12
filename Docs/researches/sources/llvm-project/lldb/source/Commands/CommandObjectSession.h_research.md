# Research: sources/llvm-project/lldb/source/Commands/CommandObjectSession.h

## Purpose
This header declares `CommandObjectSession`, the multiword command object for LLDB session-level commands.

## Important APIs/data structures
- `CommandObjectSession` derives from `CommandObjectMultiword`.
- The constructor accepts `CommandInterpreter &`.

## Control flow
There is no runtime control flow in the header. The implementation constructor registers session subcommands for transcript saving and command history.

## Dependencies
The header depends only on `lldb/Interpreter/CommandObjectMultiword.h`.

## Integration points
`CommandObjectSession` is the command interpreter's entry point for `session save` and `session history`.

## Risks
No destructor is declared here, relying on inherited virtual destruction. Constructor signature or inheritance changes would affect command-tree registration.

## Test/build signals
Build signals come from compiling `CommandObjectSession.cpp`. Runtime tests should confirm `help session`, `session save`, and `session history` are available.
