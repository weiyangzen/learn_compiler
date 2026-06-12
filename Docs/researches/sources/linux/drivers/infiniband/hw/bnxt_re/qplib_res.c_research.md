# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_res.c

## Purpose

`qplib_res.c` implements the qplib resource manager for bnxt_re. It allocates and frees page-buffer-list backed hardware queues, context tables, SGID tables, protection domain IDs, doorbell page indices, statistics DMA contexts, and the doorbell BAR mapping. It also determines PCI atomic operation support.

This file provides the memory and ID-management substrate used by RCFW, fast-path queues, context initialization, and upper verbs resource allocation.

## Important APIs/Data Structures

Public APIs include:

- Hardware queue memory: `bnxt_qplib_alloc_init_hwq()` and `bnxt_qplib_free_hwq()`.
- Context tables: `bnxt_qplib_alloc_hwctx()` and `bnxt_qplib_free_hwctx()`.
- PD IDs: `bnxt_qplib_alloc_pd()` and `bnxt_qplib_dealloc_pd()`.
- DPI/doorbell pages: `bnxt_qplib_alloc_uc_dpi()`, `bnxt_qplib_free_uc_dpi()`, `bnxt_qplib_alloc_dpi()`, and `bnxt_qplib_dealloc_dpi()`.
- Stats DMA: `bnxt_qplib_alloc_stats_ctx()` and `bnxt_qplib_free_stats_ctx()`.
- Aggregate resources: `bnxt_qplib_alloc_res()`, `bnxt_qplib_free_res()`, `bnxt_qplib_init_res()`, and `bnxt_qplib_cleanup_res()`.
- Doorbell BAR: `bnxt_qplib_map_db_bar()` and `bnxt_qplib_unmap_db_bar()`.
- PCI atomics: `bnxt_qplib_determine_atomics()`.

Important internal helpers include `__alloc_pbl()`, `__free_pbl()`, `bnxt_qplib_fill_user_dma_pages()`, TQM allocation/mapping helpers, SGID table allocation/cleanup helpers, PD/DPI table allocation helpers, and stats allocation helpers.

Key data structures are from `qplib_res.h`: `bnxt_qplib_res`, `bnxt_qplib_hwq`, `bnxt_qplib_pbl`, `bnxt_qplib_hwq_attr`, `bnxt_qplib_sg_info`, `bnxt_qplib_ctx`, `bnxt_qplib_tqm_ctx`, `bnxt_qplib_sgid_tbl`, `bnxt_qplib_pd_tbl`, `bnxt_qplib_dpi_tbl`, and `bnxt_qplib_stats`.

## Control Flow

PBL allocation starts in `__alloc_pbl()`. For kernel queues it allocates coherent DMA pages and records virtual/DMA addresses. For user queues it walks the user memory DMA blocks and records DMA addresses while leaving virtual page pointers null. `__free_pbl()` reverses this, freeing coherent pages only for kernel-backed memory and always freeing the virtual arrays.

`bnxt_qplib_alloc_init_hwq()` rounds queue depth and stride to powers of two, computes page counts including optional auxiliary slots, and chooses PBL layout. One page uses level 0; larger queues use one or two levels of indirection. The function allocates PDL/PBL/PTE pages as needed, fills DMA pointer tables with valid/last markers for queue types, initializes queue producer/consumer state, sets direct access pointers, and initializes the queue lock.

Hardware context allocation builds QPC, MRW, SRQC, CQ, TQM, and TIM tables. TQM allocation creates a PDE table, allocates per-request TQM queues based on `qcount[]`, then maps the per-queue page tables into the PDE. Freeing hardware context frees all component hardware queues and restores the saved TQM PDE level before freeing it.

Aggregate resource allocation in `bnxt_qplib_alloc_res()` sets the netdev, allocates the RCFW QP lookup table, SGID table, PD bitmap, and DPI table. Init/cleanup initialize and clear SGID entries. Free tears down QP table, SGID, PD, and DPI resources.

PD allocation uses a bitmap initialized to all ones, where a set bit means free. Allocation finds the first set bit and clears it. Deallocation sets the bit and warns if it was already set.

DPI allocation similarly uses a bitmap and per-DPI app table. Kernel DPIs use the privileged UC mapping already established in the DPI table. WC DPIs use `ioremap_wc()`, while other user DPIs use `ioremap()`. Deallocation unmaps non-kernel mappings and returns the bit to the free set.

Doorbell BAR mapping records UC/WC BAR base addresses and maps a privileged UC range from BAR region 2. DPI table allocation computes how many page-sized DPIs fit after the WC offset, clamps to firmware `max_dpi`, allocates bitmap and app table, and records the privileged DB pointer.

## Dependencies

This file depends on Linux PCI, DMA mapping, interrupt, networking, VLAN, vmalloc, and RDMA umem block iteration APIs. Internal dependencies include `roce_hsi.h`, `qplib_res.h`, `qplib_sp.h`, and `qplib_rcfw.h`.

It relies on chip/context helpers and constants from qplib headers for page levels, hardware queue types, context entry sizes, TQM layout, doorbell BAR offsets, and generation-specific behavior.

## Integration Points

`main.c` calls this layer to map the DB BAR, allocate/free aggregate qplib resources, allocate/free hardware context tables, initialize/cleanup resources, allocate/free stats DMA, allocate/deallocate privileged DPI, and determine atomic support.

`qplib_rcfw.c` uses hardware queue allocation for CREQ and CMDQ. `qplib_fp.c` uses hardware queue allocation for NQs, SRQs, QPs, CQs, ORRQ/IRRQ, and resize queues. The verbs layer uses PD and DPI allocation indirectly through qplib APIs.

The SGID table is shared with GID management in qplib slow-path code and QP modify/query paths, which translate between software SGID indices and firmware hardware IDs.

## Risks

The PBL level selection and pointer table filling are hardware-critical. Off-by-one page counts, missing `PTU_PTE_VALID`, incorrect last/next-to-last markers, or wrong direct access level for `nopte` queues can cause firmware to DMA into invalid memory.

User-memory hardware queues rely on RDMA umem DMA block iteration and do not own the pages. Free paths must not call `dma_free_coherent()` for user-backed pages.

PD and DPI bitmaps treat set bits as free, which is easy to misread. Double-free checks rely on `test_and_set_bit()` returning whether the bit was already free.

Doorbell offsets are chip- and L2-driver-dependent. Incorrect UC/WC offset setup can map the wrong BAR page or disable/enable doorbell push incorrectly.

Aggregate cleanup assumes `res->rcfw` and table pointers are valid once allocation has progressed. Partial allocation failures call `bnxt_qplib_free_res()`, so each free helper must tolerate null or partially initialized fields.

The TQM PDE level is temporarily changed after mapping. `bnxt_qplib_free_hwctx()` restores `pde.level` from `pde_level` before freeing; missing this restoration can free the wrong PBL levels.

## Test/Build Signals

Build signals include successful compilation against RDMA umem iterator APIs, PCI atomic APIs, qplib resource declarations, and hardware constants.

Runtime signals should cover hardware queue allocations across level 0, level 1, and level 2 PBL layouts; user-backed and kernel-backed queues; aggregate resource allocation/free; PD and DPI allocation exhaustion/reuse; stats context allocation/free; DB BAR map/unmap; and context table allocation on chip generations that require host context setup.

Failure-path tests should inject allocation failures at each PBL/context/table step, verify no DMA or vmalloc leaks, verify no double-unmap of DPIs or BARs, and ensure PD/DPI double frees return errors or warnings without corrupting the bitmap.
