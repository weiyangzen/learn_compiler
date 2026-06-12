# Research: sources/llvm-project/libc/test/integration/startup/gpu/rpc_stream_test.cpp

## Purpose
GPU loader RPC streaming test for variable-sized send/receive payloads.

## Important APIs/data structures
Uses `rpc::Client::Port`, `send_n`, `recv_n`, `malloc`, `free`, `inline_memcpy`, `inline_memcmp`, `inline_memset`, and GPU thread/block IDs.

## Control flow
`test_stream` sends a long string buffer and receives it back into allocated storage. `test_divergent` computes a lane-dependent offset, sends a partial byte buffer, clears it, receives into the same buffer, and verifies size/content.

## Dependencies
Depends on GPU utilities, RPC client support, memory utilities, allocator availability, and the integration harness.

## Integration points
Exercises the loader's streaming RPC path beyond fixed-size `rpc::Buffer` messages.

## Risks
Allocator failures, buffer-size mismatch, or divergent offsets can expose protocol or memory-copy bugs.

## Test/build signals
Passing requires byte-exact round trips and matching `recv_size` for both uniform and divergent streaming cases.
