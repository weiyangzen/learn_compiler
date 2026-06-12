# Research: sources/llvm-project/libc/src/__support/OSUtil/gpu/io.cpp

## Purpose
Implements GPU `write_to_stderr` through the RPC client.

## Important APIs/Data Structures
The function opens an RPC port with opcode `LIBC_WRITE_TO_STDERR` and sends message bytes with `send_n`.

## Control Flow
It opens the port, sends the string data and size, then waits for an acknowledgement receive with a void callback.

## Dependencies
It depends on local `io.h`, `cpp::string_view`, RPC client, and config macros.

## Integration Points
GPU diagnostics and assertions use this path to forward stderr output to the host.

## Risks
The call depends on host RPC progress and ignores write errors. Large messages rely on `send_n` behavior.

## Test/Build Signals
GPU tests should capture host stderr output and verify the acknowledgement prevents premature return.
