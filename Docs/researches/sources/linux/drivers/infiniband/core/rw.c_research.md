# Research: sources/linux/drivers/infiniband/core/rw.c

## Purpose

`rw.c` builds RDMA READ/WRITE work request chains for upper-layer protocols. It chooses between direct SGEs, multiple WRs, fast memory registration, signature memory registration, bio_vec direct mapping, and IOVA-coalesced bvec mapping, then provides post and destroy helpers for the resulting `rdma_rw_ctx`.

## Important APIs/Data Structures

- `enum` context types distinguish `RDMA_RW_SINGLE_WR`, `RDMA_RW_MULTI_WR`, `RDMA_RW_MR`, `RDMA_RW_SIG_MR`, and `RDMA_RW_IOVA`.
- `rdma_rw_ctx_init()` initializes a context from a scatterlist.
- `rdma_rw_ctx_init_bvec()` initializes a context directly from `bio_vec` arrays.
- `rdma_rw_ctx_signature_init()` initializes integrity/signature-offload contexts.
- `rdma_rw_ctx_wrs()` returns the first `ib_send_wr` in the prepared chain; `rdma_rw_ctx_post()` posts it.
- Destroy helpers release scatterlist, bvec, IOVA, MR, and signature resources.
- QP sizing helpers include `rdma_rw_mr_factor()`, `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, `rdma_rw_init_mrs()`, and `rdma_rw_cleanup_mrs()`.

## Control Flow

Scatterlist initialization first DMA maps the SG table and skips to the requested byte offset. RDMA READs on iWARP, reads exceeding `max_sgl_rd`, or forced-MR mode try fast-registration MRs. If MR pool exhaustion is recoverable, the code falls back to direct mapped WRs; otherwise it returns the MR error. Single-entry transfers become one WR, and multi-entry transfers become a chain of RDMA WRs with SGEs.

Bvec initialization validates non-empty input. iWARP READ and forced-MR paths build an intermediate scatterlist and register MRs. Single bvecs are mapped to one SGE. Multi-bvec transfers first try the DMA IOVA API to create one contiguous DMA range and one WR; unsupported IOVA falls back to per-bvec DMA mappings and chained WRs.

Posting calls `rdma_rw_ctx_wrs()`, which updates MR lkeys immediately before posting, wires optional invalidation and registration WRs, and either appends a caller-provided chain WR or marks the last WR signaled with the provided CQE.

## Dependencies

- RDMA verbs, MR pools, QP capabilities, DMA mapping, PCI P2P DMA headers, and bio_vec iterators.
- Device capability predicates such as `rdma_protocol_iwarp()` and `rdma_cap_read_inv()`.
- DMA IOVA helpers `dma_iova_try_alloc()`, `dma_iova_link()`, `dma_iova_sync()`, and `dma_iova_destroy()`.
- Memory-registration helpers `ib_mr_pool_get()`, `ib_map_mr_sg()`, `ib_map_mr_sg_pi()`, and `ib_update_fast_reg_key()`.

## Integration Points

ULPs use this file to size queues before QP creation, initialize MR pools on QPs, prepare READ/WRITE contexts per I/O, post the returned WR chain, and destroy the context after completion. The code integrates with integrity-capable QPs through signature MRs and with block/bio callers through bvec APIs.

## Risks

- Every successful init path requires the matching destroy helper; bvec MR and IOVA contexts explicitly warn if destroyed by the scatterlist destroy path.
- MR fallback behavior differs by protocol and force mode; iWARP correctness requires MRs for READs.
- Bvec multi-WR destroy unmaps `nr_bvec` entries, so callers must pass the same count used for initialization.
- IOVA paths depend on non-virtual DMA devices and precise mapped length tracking.
- Queue sizing must account for registration and invalidation WRs or posting can overrun SQ capacity.

## Test/Build Signals

- Build signals include exported RDMA RW helper linkage for ULPs.
- Unit or integration tests should exercise scatterlist single, scatterlist multi, MR, signature MR, bvec single, bvec multi, IOVA success, and IOVA fallback paths.
- Runtime failure signals include DMA mapping errors, MR pool `-EAGAIN`, PI mapping errors, and WR posting failures.
- QP creation tests should confirm `rdma_rw_init_qp()` and `rdma_rw_max_send_wr()` reserve enough send WRs for configured `max_rdma_ctxs`.
