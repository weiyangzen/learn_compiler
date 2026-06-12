# Research: sources/linux/drivers/infiniband/hw/cxgb4/mem.c

## Purpose

`mem.c` implements memory registration for iw_cxgb4. It writes adapter memory for TPT and PBL updates, creates DMA MRs, registers user MRs, allocates fast-registration MRs, maps scatterlists for fast registration, deregisters MRs, and invalidates tracked MR state on remote/local invalidation or fast-register failure.

## Important APIs/Data Structures

- Module parameters: `use_dsgl` enables DSGL memory writes when supported, and `inline_threshold` selects inline versus DMA memory write strategy.
- Adapter memory writers: `_c4iw_write_mem_inline()`, `_c4iw_write_mem_dma_aligned()`, `_c4iw_write_mem_dma()`, and `write_adapter_mem()`.
- TPT/PBL helpers: `write_tpt_entry()`, `write_pbl()`, `dereg_mem()`, `allocate_stag()`, `finish_mem_reg()`, `register_mem()`, and `alloc_pbl()`.
- Public RDMA operations: `c4iw_get_dma_mr()`, `c4iw_reg_user_mr()`, `c4iw_alloc_mr()`, `c4iw_map_mr_sg()`, `c4iw_dereg_mr()`, and `c4iw_invalidate_mr()`.
- `struct c4iw_mr` stores the embedded `ib_mr`, `ib_umem`, PBL/TPT attributes, fast-register page list (`mpl`), DMA address, deregistration skb, device pointer, and WR wait object.
- `struct tpt_attributes` stores STAG, PDID, permissions, PBL location, length, virtual address/FBO, page size, state, type, zero-based VA, and MW bind enable state.

## Control Flow

Adapter memory writes are abstracted by `write_adapter_mem()`. If DSGL memory writes are unsupported or disabled, or the write is below the inline threshold, it sends inline ULP memory-write work requests. Larger writes use DMA/DSGL and fall back to inline on DMA map failure.

`write_tpt_entry()` allocates or resets a STAG/TPT entry. For a new STAG it obtains a TPT resource ID, updates stats, combines the index with an 8-bit key, builds a `fw_ri_tpte`, and writes it to adapter STAG memory. For reset it zeros the entry and returns the resource/stat accounting.

`c4iw_get_dma_mr()` creates a full-range DMA MR for a PD. It allocates a driver MR, WR wait, dereg skb, fills permissions from IB access flags, writes a valid TPT entry with no PBL, inserts the MR into `rhp->mrs`, and returns the embedded `ib_mr`.

`c4iw_reg_user_mr()` validates unsupported DMA handles, length overflow, and T4/T5 length limits. It allocates a driver MR and wait state, pins user memory with `ib_umem_get()`, counts DMA blocks, allocates PBL space, writes DMA block addresses to the adapter PBL in page-sized chunks, fills TPT attributes, registers the TPT entry, inserts the MR in `rhp->mrs`, and returns `ib_mr`.

`c4iw_alloc_mr()` creates a fast-registration MR for `IB_MR_TYPE_MEM_REG`. It validates `max_num_sg` against firmware depth, allocates a coherent memory page list, allocates PBL space, allocates an initially invalid STAG/TPT entry, inserts the MR into `rhp->mrs`, and returns the MR. `c4iw_map_mr_sg()` later maps scatterlist pages into the MR page list via `ib_sg_to_pages()` and `c4iw_set_page()`.

`c4iw_dereg_mr()` removes the MR from `rhp->mrs`, frees fast-register coherent memory if present, resets the TPT entry, frees PBL space, frees kernel/user backing state, releases the WR wait, and frees the MR. `c4iw_invalidate_mr()` looks up the MR by rkey index and marks its TPT state invalid.

## Dependencies

This file depends on Linux module parameters, DMA mapping, skb allocation, atomic key generation, RDMA user memory and scatterlist iteration APIs, Chelsio ULP memory-write/FW RI TPT definitions, and local resource/PBL helpers declared in `iw_cxgb4.h`.

## Integration Points

- CQ polling calls `c4iw_invalidate_mr()` for receive-with-invalidate and failed fast-register completions.
- Resource management provides TPT IDs and PBL pool allocation/free.
- Firmware command completion uses `struct c4iw_wr_wait` and `c4iw_ref_send_wait()` through adapter memory write helpers.
- Device fatal state from `c4iw_fatal_error()` blocks new TPT writes.
- User memory registration integrates with RDMA-core `ib_umem_get()`, `rdma_umem_for_each_dma_block()`, and `ib_umem_release()`.

## Risks

- TPT/PBL writes are hardware-visible; address alignment, endianness, length units, and PBL offset calculations must stay exact.
- `write_adapter_mem()` silently falls back from DMA to inline writes on DMA map failure, which is nonfatal but can mask performance regressions.
- STAG key generation is only 8 bits and shares a static atomic counter; correctness depends on TPT index reuse and invalidation discipline.
- Error paths must unwind pinned user memory, PBL pool space, coherent memory, dereg skb, WR waits, and xarray insertion consistently.
- `c4iw_alloc_mr()` has an error path that calls `dereg_mem()` with `mhp->dereg_skb`, but this allocation path does not initialize `dereg_skb` in the shown function before that path.
- `c4iw_dereg_mr()` calls `ib_umem_release(mhp->umem)` even for MRs where `umem` is NULL; this relies on RDMA-core behavior accepting NULL.

## Test/Build Signals

- Build should validate RDMA umem iterator APIs, scatterlist mapping callback signatures, DMA mapping APIs, and firmware TPT/ULP command fields.
- Functional tests should cover DMA MR creation, user MR registration/deregistration, fast-register MR allocation, `map_mr_sg()` page-list filling, remote invalidation state changes, and failed fast-register invalidation.
- Error-path tests should force PBL allocation failure, WR wait timeout, DMA map failure fallback, user memory pin failure, xarray insert failure, and oversized T4/T5 MR length.
- Hardware-facing tests should verify registered memory works for local read/write, remote read/write, bind permissions, zero-based versus VA-based addressing, and large PBL writes crossing the inline threshold.
