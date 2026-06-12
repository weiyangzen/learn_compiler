# Research: sources/linux/drivers/staging/media/atomisp/include/mmu/isp_mmu.h

## Purpose
This header defines the classic two-level ISP MMU interface used by atomisp memory management. It provides page-size constants, address-index macros, MMU client callbacks, MMU state, map/unmap APIs, and TLB flush helpers.

## Important APIs and Data Structures
`struct isp_mmu_client` describes the hardware-specific MMU backend: name, valid/null PTE encoding, page-directory base conversion, TLB flush callbacks, and phys/PTE conversion callbacks. `struct isp_mmu` stores the client, L1 page-table pointer, L2 refcounts, base address, and page-table mutex. APIs include `isp_mmu_init()`, `isp_mmu_exit()`, `isp_mmu_map()`, `isp_mmu_unmap()`, `isp_mmu_flush_tlb_all()`, and `isp_mmu_flush_tlb_range()`.

## Control Flow
An MMU user initializes `struct isp_mmu` with a hardware client, maps one or more contiguous physical pages into an ISP virtual address range, explicitly flushes TLBs after mapping changes, unmaps ranges when buffers are released, and exits the MMU during teardown. Address macros derive L1 and L2 indexes from ISP virtual pointers, and size macros convert byte lengths to page counts.

## Dependencies
It depends on Linux integer, mutex, slab, bit, page, and physical-address types. It is consumed by the HMM BO layer, which embeds `struct isp_mmu` in `struct hmm_bo_device` and calls map/unmap while binding BO pages.

## Integration Points
`hmm_bo.h` uses this interface to bind host pages into the ISP virtual address space. `sh_mmu_mrfld.h` declares a Merrifield-specific `struct isp_mmu_client` implementation that can be passed to `isp_mmu_init()`. Hardware-specific code supplies TLB and PTE callbacks while common HMM code remains backend-independent.

## Risks
The header requires ISP page size to match kernel page size; a platform mismatch would invalidate all mapping math. `isp_mmu_map()` and `isp_mmu_unmap()` explicitly do not flush TLBs, so callers must remember to flush. `ISP_PT_TO_VIRT` is written as a `do { ... } while (0)` expression-like macro, which is suspicious if used as a value. The page-table model is fixed at 1024 L1 and 1024 L2 PTEs, matching a 32-bit-style layout.

## Test and Build Signals
Build signals include successful compilation of HMM/BO and hardware MMU clients against this interface. Runtime validation should cover init with a valid client, map/unmap of page-aligned ranges, correct L1/L2 index calculations, proper TLB flush callback invocation by callers, null-page handling, and clean teardown of page tables and refcounts.
