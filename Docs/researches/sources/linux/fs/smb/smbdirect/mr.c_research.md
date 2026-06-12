# Research: sources/linux/fs/smb/smbdirect/mr.c

## Purpose
Manages fast memory registration objects used by SMB Direct clients for RDMA read/write operations. It creates a pool of memory regions, registers iterator-backed buffers, exposes SMB Direct buffer descriptors, and deregisters or invalidates MRs after I/O.

## Important APIs/data structures
- `smbdirect_connection_create_mr_list()` and `smbdirect_connection_destroy_mr_list()` manage the per-connection MR pool.
- `smbdirect_connection_register_mr_io()` maps an `iov_iter` into an MR and posts `IB_WR_REG_MR`.
- `smbdirect_mr_io_fill_buffer_descriptor()` fills `struct smbdirect_buffer_descriptor_v1` with offset, token, and length.
- `smbdirect_connection_deregister_mr_io()` handles local invalidation if needed, DMA unmapping, state reset, ready-count wakeups, and reference release.
- `struct smbdirect_mr_io` holds the MR, scatterlist table, state, direction, work request union, invalidate completion, mutex, and kref.

## Control flow
MR list creation requires nonzero negotiated responder resources and allocates twice that number of `smbdirect_mr_io` objects. Each object gets an IB MR of the negotiated type and max FRMR depth plus a scatterlist array, then enters `SMBDIRECT_MR_READY` and increments the ready counter.

Registration first checks that the iterator fits within `max_frmr_depth`, waits for a ready MR, marks it registered, extracts iterator pages to the MR scatterlist, DMA maps the SG list, maps the MR with `ib_map_mr_sg()`, updates the rkey, fills an `IB_WR_REG_MR`, and posts it. The registration completion only checks for work completion failure; the next send is relied on for ordering.

Deregistration locks the MR. If the socket is disconnected it disables and releases resources. If local invalidation is required, it posts `IB_WR_LOCAL_INV`, waits for completion while holding a reference, then loops back. Otherwise remote invalidation is represented by setting the state invalidated. The function unmaps SG DMA, returns the MR to ready state, wakes MR waiters if needed, decrements used count, and drops the kref.

Destroying the MR list splices all MRs out of the connection list, disables each under its mutex, clears socket ownership, and drops the connection reference; outstanding users can finish deregistration later.

## Dependencies
The file depends on `internal.h` for socket state, logging, and cleanup. It uses IB MR allocation/registration/invalidation APIs, DMA SG mapping APIs, `extract_iter_to_sg()`, scatterlists, completions, mutexes, krefs, atomics, and wait queues.

## Integration points
`connect.c` creates the MR list after successful client negotiation. `socket.c` destroys it during socket destruction. Upper SMB code registers buffers, sends descriptors to the peer, and later deregisters MRs after RDMA transfer completion. `connection.c` uses send-with-invalidate support that can pair with MR lifetimes.

## Risks
MR state transitions are protected by both the connection list lock and per-MR mutex; incorrect ordering could race pool destruction with user deregistration. The code relies on callers deregistering every successfully registered MR to drop the extra kref. Local invalidation waits synchronously and can hang if completions are lost. Registration failure schedules connection cleanup and must unwind SG DMA mapping and krefs exactly once. The comment mentions recovery work, but this implementation immediately recycles invalidated MRs in deregistration.

## Test/build signals
Build signals include availability of `extract_iter_to_sg()`, IB MR type constants, `ib_update_fast_reg_key()`, and descriptor type declarations. Runtime coverage should include max-depth rejection, MR pool exhaustion/waiting, DMA map failure, `ib_map_mr_sg()` short mapping, registration completion error, local invalidation success/failure, remote invalidation path, socket teardown with outstanding MR references, and descriptor fill for non-registered states.
