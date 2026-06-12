# Research: sources/linux/include/linux/sunrpc/xprtrdma.h

## Purpose
Defines client-side RPC/RDMA slot table sizes, inline thresholds, and memory registration strategy identifiers.

## Important APIs/data structures
`RPCRDMA_MIN/DEF/MAX_SLOT_TABLE`, `RPCRDMA_MIN/DEF/MAX_INLINE`, and `enum rpcrdma_memreg` are the exposed definitions.

## Control flow
There is no runtime code here. RPC/RDMA transport setup uses the constants to size slots and inline payload thresholds, and module/user configuration may select memory registration strategy values.

## Dependencies
Self-contained constants consumed by RPC/RDMA transport implementation and user-visible configuration paths.

## Integration points
Used by the client RPC/RDMA transport and NFS over RDMA configuration.

## Risks
The memory registration enum is kernel/user API and must not remove or renumber values. Bad inline or slot limits can hurt performance or exceed device capabilities.

## Test/build signals
RPC/RDMA build coverage, sysctl/module parameter compatibility, NFS over RDMA performance/interop, and memory registration strategy tests are relevant signals.
