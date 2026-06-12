# Research: sources/linux/include/trace/events/rpcrdma.h

## Purpose
Defines the large `rpcrdma` trace system for RPC-over-RDMA client and server connection, completion, memory-registration, marshaling, receive, decode, DMA, send queue, and device registration paths.

## Important APIs/Data Structures
Event classes cover RPC/RDMA completion IDs, send flushes, MR completions, receive completions/success/flushes, replies, transports, connects, read/write chunks, memory regions, anonymous MRs, callbacks, server accepts, bad requests, server errors, DMA map failures, post chunks, send queues, and client device registration. Standalone events include inline threshold, device removal, connect/timeout ops, create MRs, no-MR errors, marshal and marshal failures, post send/receive errors, FRWR allocation/dereg/map errors, reply/error decoding, fixups, decoded segments, server decode/send/read/write/DMA errors, QP errors, and SQ post errors.

## Control Flow
Client xprtrdma and server svcrdma call sites emit events as RPC messages are marshaled, RDMA chunks are prepared, memory is mapped/registered, work requests are posted/completed, receives are decoded, and devices/connectivity change. Trace entries copy XIDs, task/client IDs, completion IDs, queue IDs, DMA direction enums, RDMA chunk types, segment positions, lengths, rkeys, status codes, and device names.

## Dependencies
Includes `linux/scatterlist.h`, `linux/sunrpc/rpc_rdma_cid.h`, `linux/tracepoint.h`, `rdma/ib_cm.h`, `trace/misc/rdma.h`, and `trace/misc/sunrpc.h`. It exports symbolic DMA directions, RPC/RDMA chunk types, and RDMA message types.

## Integration Points
This is the main trace ABI for NFS/RPC over RDMA. It lets developers correlate SUNRPC tasks with RDMA work completions, memory registration, chunk encoding/decoding, connection state, and server send/receive behavior.

## Risks
The trace surface is broad and exposes remote addresses, XIDs, rkeys, DMA addresses/lengths, completion IDs, and device names. Many events are hot-path and can be high volume. Correct interpretation requires distinguishing client `xprtrdma_*` from server `svcrdma_*` flows.

## Test/Build Signals
Build signals are successful expansion with RDMA and SUNRPC helper macros. Runtime signals are ordered connect, marshal, post-send/receive, completion, MR, and decode events during RPC-over-RDMA traffic, plus error events under injected failures.
