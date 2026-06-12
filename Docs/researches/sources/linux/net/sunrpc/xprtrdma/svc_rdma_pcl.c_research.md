# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma_pcl.c

## Purpose

`svc_rdma_pcl.c` manages parsed RPC/RDMA chunk lists for the server. It converts on-wire Read, Write, and Reply chunk lists into ordered `svc_rdma_pcl` / `svc_rdma_chunk` structures and provides a helper to process only non-payload portions of an XDR reply.

## Important APIs and Data Structures

- `struct svc_rdma_pcl` is a list of parsed chunks plus a count.
- `struct svc_rdma_chunk` records a chunk position, total length, result payload length, segment count, and flexible array of `struct svc_rdma_segment`.
- `pcl_free()` releases all chunks on a parsed chunk list.
- `pcl_alloc_call()` extracts Position Zero Read chunk segments into `rc_call_pcl`.
- `pcl_alloc_read()` groups non-zero-position Read segments by XDR position and stores chunks in ascending position order.
- `pcl_alloc_write()` parses counted Write or Reply chunks into chunk objects.
- `pcl_process_nonpayloads()` invokes an actor on all regions of an XDR buffer not already assigned to Write-list result payloads.

## Control Flow

Read-list parsing starts with a previously counted segment total. `pcl_alloc_call()` walks all Read segments, keeps only position-zero segments, and appends them to a single call chunk. `pcl_alloc_read()` walks the same list, keeps non-zero-position segments, groups them by position with `pcl_lookup_position()`, and inserts each new position in sorted order.

Write-list parsing uses `pcl_alloc_write()`. For each counted chunk, it allocates space for the advertised segment count, decodes each handle/length/offset triple, accumulates chunk length, and adds the chunk to the parsed list in wire order.

`pcl_process_nonpayloads()` is used by the server Send path. If no result payloads have been marked on Write chunks, the actor receives the whole `xdr_buf`. Otherwise it calls the actor on the prefix before the first payload, each gap between payloads, and the suffix after the last payload, excluding payload XDR padding by using `pcl_chunk_end_offset()`.

## Dependencies

The file depends on SUNRPC XDR buffer helpers, RPC/RDMA XDR decode helpers, list iteration helpers/macros declared in `svc_rdma.h` or `xprt_rdma.h`, kernel flexible allocation via `kmalloc_flex()`, and `rpcrdma` tracepoints.

## Integration Points

`svc_rdma_recvfrom.c` performs wire-list sanity checks and then calls these allocators to populate `svc_rdma_recv_ctxt` chunk lists. `svc_rdma_rw.c` consumes parsed chunks to build RDMA Read and Write WRs. `svc_rdma_sendto.c` uses parsed chunks to encode reply chunk lists, assign result payloads, and map or linearize only non-payload reply regions.

## Risks

- `pcl_alloc_read()` contains a TODO to check chunk range overlaps, so malformed but individually valid chunks could still describe overlapping positions.
- The allocators trust earlier sanity checks for segment counts and buffer bounds; callers must not bypass those checks.
- `pcl_process_nonpayloads()` assumes XDR lengths and chunk positions are 4-byte aligned.
- Correct result-payload exclusion depends on upper-layer calls to `svc_rdma_result_payload()` setting `ch_position` and `ch_payload_length` accurately.

## Test and Build Signals

Build signals are local to RPC/RDMA server support. Runtime coverage should include Read lists with position-zero and non-zero chunks, out-of-order Read positions, multi-segment Write chunks, Reply chunks, and replies where result payloads are written by RDMA while headers/tails are sent inline. Fuzzing or malformed-packet tests should target segment counts, position alignment, and list discriminators before these allocators run.
