# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_rmem.c

## Purpose
`bnge_rmem.c` manages DMA memory for BNGE rings and firmware context backing stores. It allocates/free page arrays and page tables for TX/RX/completion/NQ rings, initializes optional software shadow arrays, builds one- or two-level context page tables from firmware backing-store capabilities, configures those stores through HWRM, and wires `bnge_net` ring structures to `bnge_ring_mem_info`.

## Important APIs/Data Structures
- `bnge_alloc_ring()` and `bnge_free_ring()` allocate/free coherent DMA pages, optional page table, and optional vmalloc software memory for a `struct bnge_ring_mem_info`.
- `bnge_alloc_ctx_mem()` queries backing-store qcaps, sizes QP/SRQ/CQ/VNIC/STAT/TQM/TIM contexts, allocates backing pages, and sends backing-store configuration.
- `bnge_free_ctx_mem()` tears down all context page info and frees `bd->ctx`.
- Internal helpers `bnge_alloc_ctx_pg_tbls()`, `bnge_free_ctx_pg_tbls()`, and `bnge_setup_ctxm_pg_tbls()` manage one-level and two-level context page-table layouts.
- `bnge_init_ring_struct()` maps each NAPI/RX/TX ring object to page counts, descriptor sizes, DMA arrays, and software shadow allocations.

## Control Flow
Ring allocation optionally allocates a DMA page table, then allocates each descriptor page, initializes context memory bytes if requested, writes PTEs with valid/last bits, and allocates vmalloc software backing when configured. Context allocation first calls HWRM backing-store qcaps, skips if already initialized, calculates extra RoCE QP/SRQ resources when enabled and not in kdump, allocates each context type with appropriate page-table depth, enables relevant backing-store flags, sends all context types to firmware, and marks context memory initialized. Free paths walk all context types and instances, freeing lower-level page tables before top-level rings.

## Dependencies
- Depends on `bnge.h` for device state, RoCE flags, PCI device, and `bd->ctx`.
- Depends on `bnge_hwrm_lib.h` for backing-store qcaps and config HWRM calls.
- Depends on `bnge_rmem.h` for ring/context structures, page-size constants, context type IDs, and page attribute macros.
- Uses Linux DMA coherent allocation, vmalloc, kdump detection, PCI device access, and HSI backing-store constants.

## Integration Points
- `bnge_netdev.c` calls `bnge_init_ring_struct()` before allocating RX/TX/NQ/CP ring memory and calls `bnge_alloc_ring()`/`bnge_free_ring()` indirectly through ring setup/teardown.
- Probe or device init code outside this subset calls `bnge_alloc_ctx_mem()` after firmware qcaps and before resources that require backing store.
- `bnge_hwrm_lib.c` fills `struct bnge_ctx_mem_type` capability fields and consumes allocated page table attributes during backing-store config.
- Resource sizing from `bnge_resc.c` affects ring page counts that are later assigned here.

## Risks
- Context backing-store allocation is multi-stage; failures after partial lower-level allocations rely on later `bnge_free_ctx_mem()` or caller unwind to avoid leaks.
- Two-level page-table allocation stores lower page tables inside top-level allocated pages; freeing order must remain lower-level first.
- PTE valid/last bits differ for ring PTEs and context PTEs; wrong flags can make firmware walk invalid or unterminated page tables.
- RoCE extra QP/SRQ calculations subtract firmware-provided counts; if firmware reports inconsistent maxima, unsigned underflow could over-request memory.
- `bnge_free_ring()` assumes `rmem->vmem` is valid when `vmem_size` is nonzero; ring initialization must set both together.

## Test/Build Signals
- Build verifies context type constants and backing-store HSI fields match the firmware headers.
- Runtime validation should include probe with and without RoCE, kdump mode behavior, open/close ring allocation/free, jumbo/aggregate rings, and repeated context allocation/free.
- DMA allocation failure injection is important for ring and context unwinds.
- Regression signals include HWRM backing-store config failures, DMA allocation leaks, invalid ring page-table firmware errors, or crashes in ring free paths.
