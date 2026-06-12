# Research: sources/linux/include/linux/sunrpc/rpc_rdma_cid.h

## Purpose
Defines the shared RPC/RDMA completion ID record used to correlate send/receive completions with queues and posted work requests.

## Important APIs/data structures
`struct rpc_rdma_cid` contains `ci_queue_id` and `ci_completion_id`.

## Control flow
Client and server RDMA code initializes a CID before posting work, then includes it in completion handlers, traces, and error messages to identify the CQ and work item.

## Dependencies
Depends only on fixed-width integer types supplied by includers.

## Integration points
Embedded in RPC/RDMA send, receive, and read/write chunk contexts on both client and server sides.

## Risks
IDs are diagnostic but must be initialized before completions can race in. Reusing contexts without updating IDs can mislead error handling and tracing.

## Test/build signals
RDMA completion tracing, send/receive error logs, and RPC/RDMA build coverage are the primary signals.
