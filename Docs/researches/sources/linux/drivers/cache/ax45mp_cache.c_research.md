# Research: sources/linux/drivers/cache/ax45mp_cache.c

## Purpose
This file provides software cache-maintenance operations for Andes AX45MP systems when standard RISC-V cache block management instructions are unavailable or insufficient for noncoherent DMA.

## Important APIs/Data Structures
- `struct ax45mp_priv`: global state containing the mapped L2 controller base and verified cache line size.
- Low-level maintenance helpers: `ax45mp_cpu_cache_operation()`, `ax45mp_cpu_dcache_wb_range()`, `ax45mp_cpu_dcache_inval_range()`.
- DMA-facing callbacks: `ax45mp_dma_cache_inv()`, `ax45mp_dma_cache_wback()`, `ax45mp_dma_cache_wback_inv()`.
- Registration object: `ax45mp_cmo_ops` (`struct riscv_nonstd_cache_ops`).
- Early init hook: `ax45mp_cache_init()`.

## Control Flow
- Early boot scans DT for `andestech,ax45mp-cache`; if unavailable the initcall exits.
- If `riscv_cbom_block_size` is already zero, hardware IOCP support is assumed sufficient and the driver returns without registering software ops.
- Otherwise the driver maps the L2 controller, validates `cache-line-size` against the hardcoded 64-byte expectation, and registers nonstandard cache ops for DMA maintenance.
- Each DMA op converts the physical range to a virtual range, aligns it to cache-line boundaries, disables local IRQs, and iterates line-by-line performing paired L1 CSR operations and L2 MMIO commands until the controller reports idle.

## Dependencies
- OF address parsing and early init infrastructure.
- RISC-V noncoherent DMA framework in `<asm/dma-noncoherent.h>`.
- MMIO access to AX45MP L2 controller registers and architecture CSR writes.

## Integration Points
- The RISC-V DMA subsystem calls the registered `riscv_nonstd_cache_ops` callbacks for noncoherent devices.
- DT must expose the cache controller node and correct `cache-line-size`.
- The implementation assumes `phys_to_virt()`/`virt_to_phys()` mappings are valid for serviced DMA buffers.

## Risks
- The code assumes a fixed 64-byte line size and rejects anything else.
- It busy-waits in a tight loop for controller idle with interrupts disabled, so long maintenance ranges can add latency.
- Address translation through `phys_to_virt()` means the driver is only valid for directly mapped memory.

## Test/Build Signals
- Build signal: compiled under `CONFIG_AX45MP_L2_CACHE` and registered by `early_initcall`.
- Boot signal: failures show as missing DT resource, invalid cache-line-size, or ioremap failure.
- Runtime signal: noncoherent DMA correctness on AX45MP platforms depends on these callbacks being invoked successfully.
