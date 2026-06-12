# Research: sources/llvm-project/libc/src/__support/OSUtil/gpu/exit.cpp

## Purpose
Implements GPU `internal::exit` by notifying the RPC server and terminating the GPU program.

## Important APIs/Data Structures
The function uses `rpc::Client::Port`, RPC opcode `LIBC_EXIT`, and `gpu::end_program`.

## Control Flow
It opens an exit RPC port, performs an empty send/receive handshake to ensure the server is listening, sends the exit status, then calls `gpu::end_program`.

## Dependencies
It depends on `OSUtil/exit.h`, GPU utils, RPC client, config macros, and architecture properties.

## Integration Points
GPU libc exit paths use this implementation to communicate status to the host before ending device execution.

## Risks
If the RPC server is unavailable, exit may hang before termination. Status is written as a 32-bit value into RPC buffer data.

## Test/Build Signals
GPU integration tests should verify host receives exit status and device execution terminates after the RPC sequence.
