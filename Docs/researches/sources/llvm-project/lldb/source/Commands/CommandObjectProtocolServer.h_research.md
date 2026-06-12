# Research: sources/llvm-project/lldb/source/Commands/CommandObjectProtocolServer.h

## Purpose
Declares the top-level `protocol-server` multiword command object. It provides the minimal public interface needed for command registration.

## Important APIs/Data Structures
- `CommandObjectProtocolServer` derives from `CommandObjectMultiword`.
- Constructor accepts `CommandInterpreter &`.
- Destructor overrides the base class destructor.

## Control Flow
The header contributes no runtime flow beyond construction and destruction declarations. The `.cpp` constructor loads the `start`, `stop`, and `get` subcommands.

## Dependencies
Depends only on `CommandObjectMultiword.h` and avoids exposing socket, URI, or `ProtocolServer` headers to includers.

## Integration Points
Used by LLDB command setup code to install protocol-server management commands without knowing the concrete subcommand classes.

## Risks
The narrow declaration reduces coupling. Main risk is declaration/definition mismatch if constructor or destructor signatures change in the implementation.

## Test/Build Signals
Compiler and linker success verify interface consistency. Command-registry tests should verify that `protocol-server start`, `stop`, and `get` appear through this multiword object.
