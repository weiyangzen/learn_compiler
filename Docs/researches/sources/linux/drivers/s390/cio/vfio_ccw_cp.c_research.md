# Research: sources/linux/drivers/s390/cio/vfio_ccw_cp.c

## Purpose
`vfio_ccw_cp.c` translates a guest supplied s390 channel program into host-runnable CCWs for vfio-ccw. It copies guest CCW chains, resolves TIC targets, converts format-0 CCWs to format-1, pins guest data pages through VFIO, builds host IDALs, prepares an ORB for `ssch`, and later maps completion status back to guest addresses.

## Important APIs/Data Structures
The file defines internal `struct page_array` for IOVA/page pin tracking and `struct ccwchain` for translated CCW segments. Exported channel-program APIs are `cp_init()`, `cp_free()`, `cp_prefetch()`, `cp_get_orb()`, `cp_update_scsw()`, and `cp_iova_pinned()`. Helpers include `page_array_pin()`, `page_array_unpin_free()`, `ccwchain_handle_ccw()`, `ccwchain_loop_tic()`, `ccwchain_fetch_ccw()`, and `ccw_count_idaws()`.

## Control Flow
`cp_init()` initializes the list and copies the ORB, then `ccwchain_handle_ccw()` reads up to `CCWCHAIN_LEN_MAX` guest CCWs with `vfio_dma_rw()`, normalizes format, computes chain length, allocates a chain, and recursively follows TICs. `cp_prefetch()` walks all chain entries and translates each CCW: TICs are redirected to copied host CCWs, while data-transfer CCWs get an allocated IDAL and pinned pages. `cp_get_orb()` updates interrupt parameter, format, IDAL mode, LPM, and CPA for start-subchannel. Interrupt completion uses `cp_update_scsw()` to convert host CPA back to guest CPA, and cleanup unpins/frees every translated resource.

## Dependencies
The code depends on VFIO DMA helpers, IOMMU pin flags, s390 CCW/ORB/SCSW definitions, `asm/idals.h`, and `vfio_ccw_private.h` for the containing `vfio_ccw_private`.

## Integration Points
`vfio_ccw_fsm.c` calls `cp_init()`, `cp_prefetch()`, and `cp_get_orb()` for start I/O. `vfio_ccw_drv.c` calls `cp_update_scsw()` and `cp_free()` after interrupts. `vfio_ccw_ops.c` calls `cp_iova_pinned()` on DMA invalidation.

## Risks
The translator is sensitive to guest-controlled addresses, chain length, TIC recursion, and IDAL sizing. Partial prefetch failures intentionally shrink `ch_len` so `cp_free()` only frees translated entries. Pin coalescing assumes aligned 4K requests except 2K IDAL cases.

## Test/Build Signals
Build coverage requires s390 vfio-ccw and VFIO headers. Runtime signals include successful guest start I/O, correct final SCSW CPA remapping, no leaked pinned pages on errors, and reset on DMA unmap of pinned IOVA.
