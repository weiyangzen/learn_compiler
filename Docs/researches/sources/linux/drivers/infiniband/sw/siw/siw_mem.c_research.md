# Research: sources/linux/drivers/infiniband/sw/siw/siw_mem.c

## Purpose
`siw_mem.c` implements SIW memory object lookup, STag allocation/invalidation, memory-region attachment/detachment, user memory pinning, page-list allocation, PBL traversal, and access validation for local and remote RDMA operations.

## Important APIs/Data Structures
- `siw_mem_id2obj()` resolves an STag index through the device memory xarray under RCU and returns a kref-protected `struct siw_mem`.
- `siw_mr_add_mem()` allocates a `struct siw_mem`, assigns a random cyclic STag index, inserts it into `mem_xa`, and publishes lkey/rkey on the base MR.
- `siw_mr_drop_mem()` invalidates the STag, removes it from the xarray, and drops the memory reference.
- `siw_check_mem()` validates STag state, PD ownership, access permissions, and address bounds.
- `siw_check_sge()` resolves and caches memory references for SGEs, validates STag key match, and checks a specific interval.
- `siw_wqe_put_mem()` releases memory references held by active WQEs according to opcode.
- `siw_invalidate_stag()` invalidates a local STag after PD verification.
- `siw_pbl_alloc()` and `siw_pbl_get_buffer()` allocate and traverse fast-register PBL entries.
- `siw_umem_get()` and `siw_umem_release()` pin user memory and transform the RDMA core scatter table into SIW page chunks.

## Control Flow
Memory registration calls allocate SIW memory, choose an xarray index, and later mark the STag valid after user key bits are applied. Data-path validation calls resolve the STag index from lkey/rkey, cache the memory object in the active WQE, verify the full key, check PD/perms/bounds, and keep the reference until completion or flush. Deregistration invalidates first, uses a memory barrier to make invalidation visible, removes the xarray entry, then releases pinned pages or PBL storage when references drain.

## Dependencies
The file depends on RDMA core memory pinning (`ib_umem_get()`/`ib_umem_release()`), scatter-gather page iteration, Linux xarray, random bytes for STag index selection, krefs, DMA address abstractions, and SIW memory structs from `siw.h`.

## Integration Points
`siw_verbs.c` calls these helpers for user MR registration, DMA MR creation, FRMR allocation, MR deregistration, and SG-to-PBL mapping. `siw_qp_tx.c` validates send/read-response SGEs and fast-registers MRs. `siw_qp_rx.c` validates receive buffers and remote WRITE/READ_RESPONSE target memory. `siw_cq.c` and QP completion paths rely on memory refs being dropped before WQEs are recycled.

## Risks
STag validity and xarray removal are concurrency-sensitive because lookups can happen from process or softirq receive context. Address range checks must avoid overflow risks in `addr + len` comparisons. User memory page chunk creation assumes the umem scatter table supplies enough pages and must release partially allocated chunks on failure. Cached memory references in WQEs must be released exactly once on success, error, and flush. PBL offsets must stay monotonic and merged lengths correct for fast-register access.

## Test/Build Signals
Build signals include compatibility with `ib_umem` scatter table fields and xarray APIs. Runtime signals include successful user MR registration/deregistration, local invalidate and remote invalidate behavior, PD mismatch rejection, out-of-bounds and permission failures producing correct SIW access errors, zero-length handling, PBL map/resume correctness, and leak-free teardown under concurrent QP flush.
