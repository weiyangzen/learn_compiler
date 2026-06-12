# Research: sources/llvm-project/lldb/include/lldb/Host/PipeBase.h

## Purpose
Declares the common abstract interface for anonymous and named pipes.

## Important APIs/Data Structures
`PipeBase` with `CreateNew`, named `CreateNew`, `CreateWithUniqueName`, `OpenAsReader`, `CanRead`, `CanWrite`, pipe handle/fd accessors, fd release/close methods, `Close`, and `Delete`.

## Control Flow
Platform subclasses create or open pipe endpoints. Clients query readable/writable ends, transfer descriptor ownership with release methods, and close/delete resources when done.

## Dependencies
Uses `Status`, `Timeout`, LLVM `SmallVector`, `StringRef`, and `Error`.

## Integration Points
Base below `Pipe.h`; used by process launch redirection and host communication helpers.

## Risks
Descriptor ownership transfer is subtle: release methods must prevent later double-close. Named pipe deletion and unique name creation are platform-sensitive.

## Test/Build Signals
Tests should cover endpoint creation, unique naming, reader open, descriptor release, close idempotence, and named pipe deletion.
