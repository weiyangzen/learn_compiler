# Research: sources/linux/include/linux/sunrpc/svc_rdma.h

## Purpose
Declares the server-side RPC/RDMA transport, connection state, receive/send contexts, chunk I/O contexts, statistics, and RDMA send/receive/read/write entry points.

## Important APIs/data structures
`struct svcxprt_rdma`, `svc_rdma_chunk_ctxt`, `svc_rdma_recv_ctxt`, `svc_rdma_write_info`, and `svc_rdma_send_ctxt` are central. APIs initialize completion IDs, post receives/sends, manage context pools, process read lists, prepare write/reply chunks, map replies, send errors, wait for SQ space, and initialize/cleanup the transport class.

## Control flow
The server accepts an RDMA connection, posts receives, parses incoming RPC/RDMA chunks into parsed chunk lists, pulls Read chunks into request pages, dispatches the RPC, maps Write or Reply chunks for the response, posts send work requests, and releases RDMA contexts on completion.

## Dependencies
Depends on SUNRPC XDR, server sockets/transports, RPC/RDMA wire helpers, completion IDs, parsed chunk lists, RDMA removal notifications, percpu counters, and RDMA CM/IB verbs.

## Integration points
Used by NFSD over RDMA and shared with service transport registration plus optional backchannel RDMA support.

## Risks
RDMA memory registration, SQ ticketing, context reuse, completion ordering, page ownership, and chunk bounds are high-risk. Incorrect credit or inline threshold handling can stall peers.

## Test/build signals
NFSoRDMA interoperability, RDMA read/write chunk tests, hot-unplug, completion error paths, SQ starvation counters, and KASAN/DMA-debug reports are key signals.
