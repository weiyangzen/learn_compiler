# Research: sources/linux/drivers/ata/pata_octeon_cf.c
## Purpose
This driver binds Cavium Octeon bootbus CompactFlash hardware to libata. It supports three board layouts: 8-bit PIO, 16-bit PIO, and 16-bit True IDE with optional bootbus DMA completion interrupts.

## Important APIs/Data Structures
`struct octeon_cf_port` stores per-port DMA state, chip-select numbers, the delayed-finish `hrtimer`, and the mapped bootbus DMA register base. The main callbacks are `octeon_cf_set_piomode()`, `octeon_cf_set_dmamode()`, the custom 8-bit and 16-bit `sff_data_xfer` routines, `octeon_cf_qc_issue()`, `octeon_cf_interrupt()`, and `octeon_cf_shutdown()`.

## Control Flow
`octeon_cf_probe()` reads device-tree properties, maps chip-select windows, chooses one of the three register layouts, and fills a single libata port. For PIO traffic libata falls back to the selected `ata_sff` path, while DMA traffic goes through `octeon_cf_qc_issue()` -> `octeon_cf_dma_setup()` -> `octeon_cf_dma_start()` and completes in `octeon_cf_interrupt()` or the hrtimer-based `octeon_cf_delayed_finish()` retry path if the card keeps `BSY` or `DRQ` asserted after DMA completion.

## Dependencies
The file depends on libata SFF helpers, Octeon CSR accessors such as `cvmx_read_csr()` and `cvmx_write_csr()`, the OF/platform resource APIs, and the high-resolution timer subsystem. Timing calculations rely on `ata_timing_compute()` and the SoC I/O clock reported by `octeon_get_io_clock_rate()`.

## Integration Points
The driver matches the `cavium,ebt3000-compact-flash` compatible string and consumes properties such as `cavium,true-ide`, `cavium,bus-width`, and `cavium,dma-engine-handle`. It registers as a platform driver, exposes a standard libata host, and uses the platform shutdown hook to stop DMA and assert a software reset before poweroff or reboot.

## Risks
The code rewrites fields inside the shared static `octeon_cf_ops` structure during probe, so multiple heterogeneous instances could overwrite each other's function pointers. The driver also carries three incompatible register models in one file, and the DMA completion path depends on bootbus-specific semantics plus an hrtimer fallback, which makes timing bugs or partial-transfer errors hard to reason about.

## Test/Build Signals
Build-time wiring is via `module_init()` and the OF match table, and runtime logs print the driver version plus the detected bus width and True IDE state. The `enable_dma` module parameter is the main behavior switch, and successful builds need both libata support and Octeon platform support for the CSR and bootbus interfaces.
