# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-fpa.h

## Purpose
This header provides the operational software interface to the Octeon Free Pool Allocator. It turns the raw CSR definitions into inline allocation, free, async-allocation, and enable/shutdown helpers for fixed-size hardware pools.

## Important APIs/Data Structures
- Pool constants: `CVMX_FPA_NUM_POOLS`, `CVMX_FPA_MIN_BLOCK_SIZE`, and `CVMX_FPA_ALIGNMENT`.
- `cvmx_fpa_iobdma_data_t` describes the IOBDMA request format used for async allocation.
- `cvmx_fpa_pool_info_t` and the external array `cvmx_fpa_pool_info[]` track software metadata for each pool.
- Inline helpers: `cvmx_fpa_get_name`, `cvmx_fpa_get_base`, `cvmx_fpa_is_member`, `cvmx_fpa_enable`, `cvmx_fpa_alloc`, `cvmx_fpa_async_alloc`, `cvmx_fpa_free_nosync`, and `cvmx_fpa_free`.
- External APIs: `cvmx_fpa_shutdown_pool` and `cvmx_fpa_get_block_size`.

## Control Flow
`cvmx_fpa_enable()` reads `CVMX_FPA_CTL_STATUS`, warns if the allocator is already enabled, normalizes watermark settings for pools 1-7, then writes the enabled status back. Allocation reads from the FPA device address for the chosen pool. Async allocation builds an IOBDMA descriptor and submits it with `cvmx_send_single`. Free paths encode a pointer and pool into an IO address and write it back, with `cvmx_fpa_free()` adding a `CVMX_SYNCWS` barrier before the store.

## Dependencies
- Includes `<linux/delay.h>`, `<asm/octeon/cvmx-address.h>`, and `<asm/octeon/cvmx-fpa-defs.h>`.
- Uses external CVMX helpers such as `cvmx_read_csr`, `cvmx_write_csr`, `cvmx_write_io`, `cvmx_send_single`, and `cvmx_dprintf`.
- Relies on `cvmx_fpa_pool_info[]` being initialized consistently with actual pool backing memory.

## Integration Points
- Packet buffers, WQEs, and command-buffer pools all depend on this API for fast fixed-size allocation.
- `cvmx-cmd-queue.h` uses `cvmx_fpa_alloc` to grow chained command buffers.
- Shutdown and diagnostics use the external pool metadata and `cvmx_fpa_shutdown_pool()`.

## Risks
- Freeing with the wrong pool ID or wrong cache-line count can corrupt pool state.
- `cvmx_fpa_free_nosync()` skips the ordering barrier and is only safe when callers already established the required visibility.
- The enable path mutates watermark settings, so code assuming bootloader-programmed defaults may be surprised.
- Software metadata in `cvmx_fpa_pool_info[]` is not self-validating against hardware.

## Test/Build Signals
- Build signal is successful compilation and linkage of all CVMX allocator users.
- Runtime signals include successful pool enablement, repeated alloc/free cycles, async allocation completion to scratchpad, and clean shutdown counts from `cvmx_fpa_shutdown_pool()`.
