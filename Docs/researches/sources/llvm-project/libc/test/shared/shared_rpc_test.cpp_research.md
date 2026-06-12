# Research: sources/llvm-project/libc/test/shared/shared_rpc_test.cpp

## Purpose
Unit test for shared RPC server/process buffer ownership mechanics.

## Important APIs/data structures
Uses `::rpc::Server::allocation_size`, `::rpc::Process<false>`, `::rpc::Process<true>`, lane masks, port indices, inbox/outbox state, and process locks.

## Control flow
The test allocates a shared buffer, constructs two opposing processes, locks the same port in both, verifies initial state, flips process A's outbox, waits for process B ownership, then unlocks.

## Dependencies
Depends on `shared/rpc.h`, `shared/rpc_server.h`, and libc unit-test assertions.

## Integration points
Exercises the shared-memory protocol underpinning host/device or bidirectional RPC implementations.

## Risks
This single test focuses on one lane and one port, so it is a protocol sanity check rather than exhaustive concurrency coverage.

## Test/build signals
Passing requires expected inbox/outbox values and ownership availability transitions.
