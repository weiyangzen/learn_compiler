# Research: sources/llvm-project/libc/test/integration/startup/gpu/rpc_interface_test.cpp

## Purpose
GPU loader RPC interface test for arbitrary mirrored send/receive sequences.

## Important APIs/data structures
Uses `rpc::Client::Port`, `client.open<LIBC_TEST_INTERFACE>()`, `send`, `recv`, and `rpc::Buffer`.

## Control flow
`test_interface` opens a port, performs a sequence of sends and receives that update a counter, and tests both ending with send and ending with receive. `TEST_MAIN` runs both variants.

## Dependencies
Depends on RPC client support, GPU utilities, and the integration test harness.

## Integration points
Verifies client/server protocol sequencing used by GPU startup RPC.

## Risks
Any mismatch between host-side mirrored operations and device order can deadlock or produce the wrong count.

## Test/build signals
Passing requires the final counter value to be `9` for both terminal-operation variants.
