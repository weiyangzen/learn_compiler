# Research: sources/linux/drivers/mtd/spi-nor/controllers/hisi-sfc.c

## Purpose
`hisi-sfc.c` is a platform driver for the HiSilicon FMC SPI NOR controller. It implements SPI NOR controller operations using memory-mapped control registers, a shared DMA buffer, and per-chip child device nodes.

## Important APIs/Data Structures
- Register macros define FMC configuration, command, operation, interrupt, DMA, and timing fields.
- `enum hifmc_iftype` maps SPI NOR protocols to controller bus-width modes.
- `struct hifmc_priv` stores chip-select, maximum clock rate, and host pointer for one flash.
- `struct hifmc_host` stores MMIO bases, clock, coherent DMA buffer, registered NOR devices, and a mutex.
- `hisi_controller_ops` supplies SPI NOR operations: prepare, unprepare, read_reg, write_reg, read, and write.

## Control Flow
Probe allocates the host, maps `control` and `memory` resources, gets the clock, sets a 32-bit DMA mask, allocates a 4 KiB coherent DMA buffer, enables the clock long enough to initialize timing, and registers all available child flash nodes. Each child gets a `struct spi_nor`, private chip data from `reg` and `spi-max-frequency`, controller operations, hardware capabilities, `spi_nor_scan()`, and `mtd_device_register()`.

Operations lock the host in `prepare()`, set the clock to the chip rate, and enable it. Register reads/writes program command/data-count/chip-select registers, start an operation, poll for completion, and copy data through the I/O window. Bulk reads/writes are split into 4 KiB DMA chunks, configure address mode and bus protocol, program DMA registers, start the operation, poll completion, and copy to or from the coherent buffer. Remove unregisters all registered MTD devices and destroys the mutex.

## Dependencies
The file depends on platform device probing, OF child nodes, devm MMIO mapping, clocks, coherent DMA, MTD and SPI NOR core APIs, mutexes, and `readl_poll_timeout()`.

## Integration Points
It binds to `hisilicon,fmc-spi-nor` and builds from `CONFIG_SPI_HISI_SFC`. It registers each child flash as an MTD device through the SPI NOR core, so MTD partitions and users are layered above the resulting `mtd_info`.

## Risks
Only two chip selects are stored, controlled by `HIFMC_MAX_CHIP_NUM`; extra children are warned and ignored after registration reaches the limit. All chips share one DMA buffer and one lock, so locking correctness is critical. DMA length is chunked to 4 KiB and uses a 32-bit DMA address register. The driver has no erase callback in its controller ops, relying on SPI NOR core register commands for erase sequencing.

## Test/Build Signals
Build tests should enable `CONFIG_SPI_HISI_SFC` on HiSilicon and `COMPILE_TEST` targets. Runtime tests should cover multiple child chips, missing `reg` or `spi-max-frequency`, clock rate switching, 3-byte and 4-byte address modes, standard/dual/quad reads, DMA chunk boundaries, timeout handling, and MTD unregister on probe failure/remove.
