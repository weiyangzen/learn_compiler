# Research: sources/linux/fs/smb/smbdirect/rw.c

## Purpose
Implements server-side RDMA read/write transmission using RDMA RW helper contexts and SMB Direct buffer descriptors supplied by the peer. It converts local buffers into scatterlists, consumes negotiated RDMA RW credits, posts RDMA read or write work requests, waits for completion, and returns credits.

## Important APIs/data structures
- `smbdirect_connection_rdma_xmit()` is the exported RDMA read/write entry point.
- `smbdirect_connection_wait_for_rw_credits()` waits on `sc->rw_io.credits`.
- `smbdirect_connection_calc_rw_credits()` derives credit cost from page count and negotiated pages-per-credit.
- `smbdirect_connection_rdma_get_sg_list()` converts a contiguous kernel/vmalloc buffer into scatterlist entries.
- `struct smbdirect_rw_io` wraps `rdma_rw_ctx`, SG table, completion pointer, error status, socket pointer, and completion CQE.

## Control flow
`smbdirect_connection_rdma_xmit()` first requires a connected socket and checks `buf_len` against negotiated `max_read_write_size`. It walks the descriptor array, clamps descriptor lengths to the remaining buffer, rejects zero-length descriptors, counts how many descriptors are used, and sums needed RW credits. After waiting for credits, it allocates one `smbdirect_rw_io` per descriptor, builds a chained SG table for each local buffer slice, initializes an RDMA RW context with peer offset/token and direction, and links all RDMA work requests into a single chain. It posts the first WR, waits on a stack completion signaled by the final operation, frees all contexts, returns credits, wakes waiters, and returns the completion error.

Completion callbacks share `smbdirect_connection_rdma_rw_done()`, which records `-EIO` and schedules cleanup on non-flush errors before completing the caller's wait.

## Dependencies
The file depends on `internal.h` for socket state, credit waits, logging, buffer descriptor type declarations, and cleanup. It uses RDMA RW helper APIs, IB send completions, scatterlist chained allocation, `vmalloc_to_page()`, `kmap_to_page()`, completions, atomics, and wait queues.

## Integration points
`accept.c` computes server RW credits during accept initialization. `connection.c` creates the QP with `max_rdma_ctxs` sized from those credits. Upper SMB server code calls `smbdirect_connection_rdma_xmit()` to satisfy peer-directed RDMA transfers using descriptors from SMB messages.

## Risks
The debug log prints remaining `buf_len` after descriptor walking, which is normally zero and may not reflect original length. Descriptor adjustment mutates `desc[i].length` when the descriptor exceeds remaining buffer, so callers must tolerate in-place clamping. Credits are returned in the common `out` path even after partial allocation failures; because credits are acquired before allocation, that is correct, but `credits_needed` must match the earlier wait. Completion uses a single stack completion and then reads the last message's error; multi-descriptor error ordering depends on RDMA RW helper completion behavior. SG construction assumes the local buffer is kernel/vmalloc addressable.

## Test/build signals
Build signals include RDMA RW helper function signatures, buffer descriptor declarations, and chained SG APIs. Runtime tests should cover read and write directions, multi-descriptor transfers, descriptor length clamping, zero descriptor length rejection, max read-write size rejection, insufficient credits and wakeup, allocation/SG/RDMA context failures, post-send failure, completion error, flush during disconnect, and vmalloc versus direct-mapped buffers.
