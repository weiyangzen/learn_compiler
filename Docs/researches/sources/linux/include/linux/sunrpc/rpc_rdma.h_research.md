# Research: sources/linux/include/linux/sunrpc/rpc_rdma.h

## Purpose
Defines wire-level RPC-over-RDMA version 1 constants, message types, connection-private data, and XDR helpers for RDMA segments and read chunks.

## Important APIs/data structures
`RPCRDMA_VERSION`, inline threshold constants, header length macros, `enum rpcrdma_errcode`, `enum rpcrdma_proc`, `struct rpcrdma_connect_private`, buffer-size encode/decode helpers, and `xdr_encode/decode_rdma_segment()` and read-segment helpers are the main APIs.

## Control flow
Connection setup exchanges the private extension fields. RPC/RDMA send/receive paths encode or decode RDMA segment handles, lengths, offsets, and read positions as big-endian XDR words, then dispatch based on RDMA_MSG/NOMSG/ERROR types.

## Dependencies
Depends on integer types, bit operations, byte-order helpers, and XDR hyper encode/decode helpers.

## Integration points
Shared by client and server RPC/RDMA transports and chunk-list parsing/mapping code.

## Risks
Wire encoding is strict; endian mistakes, length miscalculation, or private-field reordering breaks interoperability. Buffer size encoding assumes kilobyte granularity.

## Test/build signals
RPC/RDMA client/server interop, malformed chunk handling, version/error reply tests, and XDR encode/decode unit coverage are useful signals.
