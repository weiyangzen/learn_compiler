# Research: sources/linux/drivers/infiniband/hw/mlx4/mr.c

## Purpose
`mr.c` implements mlx4 memory registration verbs. It creates DMA MRs, registers and reregisters user MRs, writes user-memory DMA blocks into mlx4 MTTs, deregisters MRs, allocates/deallocates memory windows, and supports fast-registration MRs mapped from scatterlists.

## Important APIs/Data Structures
- `convert_access()` maps RDMA `IB_ACCESS_*` flags to mlx4 permission bits, always including local read.
- `mlx4_ib_get_dma_mr()` allocates and enables a whole-address-space DMA MR for a PD.
- `mlx4_ib_umem_write_mtt()` iterates umem DMA blocks at an MTT page shift and writes them into the mlx4 MTT.
- `mlx4_get_umem_mr()` wraps `ib_umem_get()` and may add local-write access for writable VMAs so later reregistration can safely grant write access without repinning.
- `mlx4_ib_reg_user_mr()` pins user memory, chooses the best supported page size, allocates an mlx4 MR/MPT/MTT, writes MTT entries, enables the MR, and returns lkey/rkey/page size.
- `mlx4_ib_rereg_user_mr()` changes PD, access, and/or translation data in an existing MR through hardware MPT get/change/write helpers.
- `mlx4_ib_alloc_mr()` allocates a fast-reg MR and a DMA-mapped private page list for later `map_mr_sg`.
- `mlx4_ib_map_mr_sg()` converts an SG list to page addresses using `ib_sg_to_pages()` and stores present-marked big-endian MTT entries in the private page list.
- `struct mlx4_ib_mr` and `struct mlx4_ib_mw` are declared in `mlx4_ib.h` and store the RDMA object plus mlx4 core MR/MW state.

## Control Flow
DMA MR allocation is the simplest path: allocate `mlx4_ib_mr`, call `mlx4_mr_alloc()` with IOVA 0 and size `~0ull`, enable the MR, publish the hardware key as both lkey and rkey, and free on errors.

User MR registration allocates the wrapper, pins user pages through `mlx4_get_umem_mr()`, computes an optimal MTT page shift with `mlx4_ib_umem_calc_optimal_mtt_size()`, allocates the mlx4 MR with the selected page count/shift, writes each umem DMA block into the MTT, enables the MR, sets lkey/rkey and `ibmr.page_size`, and unwinds in reverse order on failures. Reregistration first obtains the hardware MPT entry. It may change PD, validate and change access, or clean old translation resources and repin/rewrite new memory. Finally it writes the MPT back and releases the MPT entry; on translation failures deregistration is expected to free remaining resources.

Fast-reg MR allocation validates type and `max_num_sg`, allocates a zeroed wrapper, allocates an mlx4 MR, allocates one DMA-mapped private page used as a page list, enables the MR, and returns keys. Mapping an SG list resets `npages`, syncs the private page list for CPU, lets `ib_sg_to_pages()` call `mlx4_set_page()` for each page, then syncs the list back for device access.

## Dependencies
This file depends on Linux slab allocation, VMA lookup under `mmap_read_lock()`, DMA mapping/sync APIs, RDMA umem and scatterlist iterators, RDMA access flag helpers, and mlx4 core MR/MW/MTT/MPT helpers. It depends on `mlx4_ib.h` for wrapper structures, conversion helpers, mlx4 page-size helper, and exported prototypes.

## Integration Points
`main.c` installs these functions in RDMA core operation tables: `get_dma_mr`, `reg_user_mr`, `rereg_user_mr`, `dereg_mr`, `alloc_mr`, `map_mr_sg`, and optional `alloc_mw`/`dealloc_mw`. QP send paths can use fast-reg MRs after `mlx4_ib_map_mr_sg()` populates their page lists. The hardware-facing calls integrate with mlx4 core memory tables and protection domains allocated in `main.c`.

## Risks
Access-right reregistration is sensitive: the code permits write access only if the original umem was pinned writable, and `mlx4_get_umem_mr()` intentionally broadens access for writable VMAs. Translation reregistration cleans old resources before acquiring new umem, so failure paths must leave `mmr->umem` and hardware state safe for later deregistration. `mlx4_ib_umem_write_mtt()` assumes the page shift matches the allocated MTT and umem DMA block iteration. Fast-reg page-list allocation rounds size for DMA cacheline alignment and uses one page; this relies on `MLX4_MAX_FAST_REG_PAGES` staying within that bound. `mlx4_set_page()` must prevent `npages` overflow or the DMA page list would be corrupted.

## Test/Build Signals
Build signals include successful compilation with current RDMA umem iterator, `ib_sg_to_pages()`, mlx4 MR/MW APIs, and the `mlx4_ib_umem_calc_optimal_mtt_size()` inline. Runtime signals include successful DMA MR allocation, user MR registration over varied page sizes and access flags, local-write reregistration behavior for writable versus read-only mappings, PD/access/translation reregistration success and failure cleanup, MR deregistration with and without umem, type 1/type 2 MW allocation when enabled, fast-reg MR allocation up to `MLX4_MAX_FAST_REG_PAGES`, SG mapping with correct `npages`, and no DMA mapping leaks on error paths.
