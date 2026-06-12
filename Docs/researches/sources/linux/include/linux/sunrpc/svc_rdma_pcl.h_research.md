# Research: sources/linux/include/linux/sunrpc/svc_rdma_pcl.h

## Purpose
Defines parsed RPC/RDMA chunk-list structures and iteration helpers used by the server RDMA transport.

## Important APIs/data structures
`struct svc_rdma_segment`, `svc_rdma_chunk`, and `svc_rdma_pcl` represent segments, chunks, and parsed lists. Helpers include `pcl_init()`, `pcl_is_empty()`, `pcl_first_chunk()`, `pcl_next_chunk()`, `pcl_for_each_chunk`, `pcl_for_each_segment`, `pcl_chunk_end_offset()`, and allocation/free/process APIs.

## Control flow
Receive parsing allocates call, read, write, or reply chunks into lists. RDMA processing iterates chunks and segments to move payload or nonpayload data, then frees parsed lists after request completion.

## Dependencies
Depends on kernel lists, XDR alignment helpers, receive contexts, and XDR buffers.

## Integration points
Used by `svc_rdma_recvfrom`, RDMA read/write processing, reply mapping, and result-payload handling.

## Risks
Flexible segment arrays require correct allocation sizing. Empty-list iteration macros assume the caller checks when needed. Chunk length, position, and XDR alignment must be validated against request buffers.

## Test/build signals
RPC/RDMA malformed chunk tests, multi-segment read/write chunks, reply chunk mapping, and memory leak checks around `pcl_free()` are useful signals.
