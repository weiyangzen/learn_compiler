# Research: sources/linux/drivers/net/ethernet/marvell/mvneta_bm.c

## Purpose
`mvneta_bm.c` implements the platform driver for the Marvell NETA Buffer Manager (BM). It owns BM register programming, SRAM/BPPI allocation, BM pool initialization and destruction, and the exported pool operations consumed by the NETA Ethernet driver when `CONFIG_MVNETA_BM` is enabled.

## Important APIs and Data Structures
- `mvneta_bm_probe()` and `mvneta_bm_remove()` are the platform-driver lifecycle hooks for the compatible string `marvell,armada-380-neta-bm`.
- `mvneta_bm_get()` and `mvneta_bm_put()` expose the BM platform device state to users that have a device-tree node.
- `mvneta_bm_pool_use()` allocates and configures a BM pool for a port/type pair, then fills it through the generic `hwbm_pool` allocator.
- `mvneta_bm_construct()` is the `hwbm_pool.construct` callback: it writes the buffer virtual address into the first word, DMA maps the buffer, and pushes the physical address to BM hardware.
- `mvneta_bm_bufs_free()` and `mvneta_bm_pool_destroy()` drain buffers, unmap DMA, free `hwbm` buffers, free the coherent pool pointer array, and disable the hardware pool.
- The implementation operates on `struct mvneta_bm`, `struct mvneta_bm_pool`, and `struct hwbm_pool`, with register definitions and inline BPPI helpers supplied by `mvneta_bm.h`.

## Control Flow
Probe allocates `struct mvneta_bm`, maps registers, enables the clock, allocates BPPI SRAM via a genalloc pool, initializes pool metadata, and registers driver data. Initialization masks/clears BM interrupts, configures burst size, starts the BM unit, resets each pool pointer, applies device-tree pool capacity and packet-size properties, and writes pool sizes to hardware.

Pool use starts with sharing/type checks. Long pools cannot be shared by ports, and short pools cannot be mixed with other types. A fresh pool gets its `hwbm_pool` fields populated, a coherent BPPE array allocated and aligned, MBUS target attributes derived for the DMA address, hardware base/xbar/pool-enable registers written, and buffers added through `hwbm_pool_add()`.

Removal iterates all four pools with an all-ports map, destroys each pool, releases BPPI SRAM, writes the BM stop command, and disables the clock.

## Dependencies
The file depends on Linux platform-driver, device-tree, clock, DMA mapping, genalloc SRAM, MBUS, and networking buffer-manager APIs. It includes `mvneta_bm.h` for register offsets, pool constants, structures, and BPPI accessors. It references `MVNETA_RX_BUF_SIZE()` and generic `hwbm_*` interfaces from the included headers.

## Integration Points
- Exported symbols are the integration contract for the NETA network driver: `mvneta_bm_construct`, `mvneta_bm_pool_use`, `mvneta_bm_bufs_free`, `mvneta_bm_pool_destroy`, `mvneta_bm_get`, and `mvneta_bm_put`.
- Device-tree integration is through the BM platform node, `internal-mem`, and optional `poolN,capacity` / `poolN,pkt-size` properties.
- Hardware integration is direct MMIO programming of BM config, command, interrupt, xbar, pool base, pointer, and size registers.
- DMA integration uses coherent memory for buffer-pointer entries and streaming DMA mappings for packet buffers.

## Risks
- Several address paths cast virtual addresses or DMA addresses to `u32`, which is appropriate only if the target hardware and build assumptions keep these addresses representable.
- `mvneta_bm_pool_use()` returns `NULL` after partial pool creation/fill failures without fully unwinding all previously allocated hardware state.
- `mvneta_bm_bufs_free()` skips zero physical addresses as a workaround, so `hwbm_pool.buf_num` may remain nonzero and trigger warnings.
- Pool sharing policy is subtle: `port_map` is tested and modified in multiple paths, but this file does not show the caller-side update discipline.
- `mvneta_bm_construct()` stores the virtual address in the first four bytes of a buffer, so buffer layout assumptions are part of the hardware contract.

## Test and Build Signals
- The source is guarded by the `CONFIG_MVNETA_BM` integration visible in `mvneta_bm.h`; with the option disabled, callers see no-op stubs instead.
- Build coverage should include this file with platform-driver and exported-symbol references enabled, plus a configuration where `CONFIG_MVNETA_BM` is disabled to validate the header stubs.
- Runtime signals are probe success logs, device-tree capacity warnings, pool allocation warnings, DMA mapping failures, and BM teardown warnings for buffers that could not be freed.
