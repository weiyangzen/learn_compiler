# Research: sources/llvm-project/libc/test/integration/startup/gpu/rpc_divergence_test.cpp

## Purpose
GPU loader RPC test for divergent lane participation and repeated host/device operations.

## Important APIs/data structures
Uses `gpu::get_thread_id`, `rpc::client.open`, RPC ports, entropy/xorshift helpers, and `LIBC_TEST_INCREMENT`.

## Control flow
Device lanes derive variable work counts, call an increment RPC helper, and assert returned counts or completion semantics while running under large thread/block loader dimensions.

## Dependencies
Depends on GPU utility functions, RPC client support, and integration assertions.

## Integration points
Stresses the RPC layer when not all lanes follow identical control flow.

## Risks
Divergence-sensitive behavior can fail only under particular wavefront sizes or scheduling, making loader arguments part of the test contract.

## Test/build signals
Configured with many threads and blocks; success means the RPC server tolerates divergent lane activity without deadlock or count mismatch.
