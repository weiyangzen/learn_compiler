# Research: sources/linux/drivers/mmc/host/au1xmmc.c

## Purpose

`au1xmmc.c` implements the MMC/SD/SDIO host driver for Alchemy Au1xxx SoC SD controllers. It is a legacy platform/MMIO driver with board-specific power/card-detect/write-protect callbacks, optional Au1xxx DBDMA acceleration on supported CPUs, PIO fallback, simple workqueue-based request completion, and sleep PM reset handling.

## Important APIs and Data Structures

- `struct au1xmmc_host` holds the `mmc_host`, active request, MMIO base, clock/bus/power state, status, DMA and PIO progress, TX/RX DBDMA channels, IRQ, completion/data work items, platform data, resources, and peripheral clock.
- Host flags such as `HOST_F_XMIT`, `HOST_F_RECV`, `HOST_F_DMA`, `HOST_F_DBDMA`, `HOST_F_ACTIVE`, and `HOST_F_STOP` describe direction and transfer mode.
- Host status values `HOST_S_IDLE`, `HOST_S_CMD`, `HOST_S_DATA`, and `HOST_S_STOP` gate command/data/stop flow.
- `au1xmmc_ops` wires `.request`, `.set_ios`, `.get_ro`, `.get_cd`, and `.enable_sdio_irq`.
- Register helper macros, such as `HOST_STATUS()`, `HOST_CONFIG()`, `HOST_TXPORT()`, and `HOST_CMD()`, map named controller registers from `au1100_mmc.h`.
- DBDMA setup uses `au1xxx_dbdma_chan_alloc`, `au1xxx_dbdma_put_source`, `au1xxx_dbdma_put_dest`, and `au1xxx_dbdma_start`.

## Control Flow

Probe allocates the MMC host, claims and maps MMIO, gets the IRQ and peripheral clock, configures MMC limits based on CPU type, requests the IRQ, enables the clock, sets up board card-detect if available, applies platform capability masks, initializes work items, optionally initializes DBDMA, registers a LED trigger if provided, resets the controller, and calls `mmc_add_host`.

Requests enter `au1xmmc_request()`, which requires the controller to be idle, stores the active request, rejects missing media, flushes the FIFO and prepares data when present, then sends the command. `au1xmmc_prepare_data()` maps the scatterlist, programs block size, fills DBDMA descriptors when DMA is enabled, or enables PIO FIFO interrupts and initializes PIO counters. `au1xmmc_send_command()` encodes response and data command types, writes the argument and command register, and waits for the hardware GO bit to clear.

The IRQ handler processes SDIO, timeout, command-complete, and PIO FIFO conditions. Command completion reads responses, checks command CRC/status errors, and starts DBDMA when needed. PIO functions move small bursts through TX/RX ports until the transfer is done. DBDMA completion optionally sends CMD12 and queues `data_bh_work`; data completion unmaps DMA, calculates `bytes_xfered`, checks CRC errors, and completes the request.

## Dependencies

- Alchemy architecture headers: `au1000.h`, `au1xxx_dbdma.h`, and `au1100_mmc.h`.
- Linux MMC core and SDIO IRQ signaling.
- Platform data callbacks from `struct au1xmmc_platform_data` for power, card detect, write protect, card-detect setup, capability masking, and optional LED.
- Clock, IRQ, MMIO, DMA mapping, scatterlist, highmem local mapping, workqueue, and LED class APIs.

## Integration Points

- The platform driver is named `au1xxx-mmc` and exports `MODULE_ALIAS("platform:au1xxx-mmc")`.
- CPU type controls DBDMA availability, maximum segment size, IRQ sharing, maximum clock, and 8-bit capability on Au1300 SD0.
- Board card-detect setup can enable external detection; otherwise the driver marks the host as polling.
- SDIO IRQ enable toggles `SD_CONFIG_SI` and IRQ handler calls `mmc_signal_sdio_irq()`.
- Sleep PM disables controller registers on suspend and re-runs controller reset on resume.

## Risks

- The driver uses legacy architecture-specific DBDMA APIs and direct raw MMIO, so portability and testability are limited.
- DBDMA descriptor count is one, making scatterlist and max segment assumptions important.
- Command sending busy-waits on the GO bit and data completion busy-waits on transmit busy clearing.
- Error/status handling around disabled `SD_STATUS_DD` code and PIO receive edge cases is fragile.
- `au1xmmc_finish_request()` masks `host->flags` with `HOST_F_ACTIVE | HOST_F_DMA`, preserving only selected bits; changes must preserve expected mode state across requests.

## Test and Build Signals

- Build requires the Alchemy MIPS platform headers and DBDMA support; non-Alchemy builds will not exercise this source.
- Runtime probe logs report controller ID, mapped base, and selected `dma` or `pio` mode.
- Test coverage should include Au1100/Au1200 shared IRQ behavior, Au1300 non-shared IRQ and 8-bit capability, PIO read/write, DBDMA read/write, multi-block stop handling, SDIO IRQ signaling, board power/card-detect callbacks, and suspend/resume.
- Static checks should inspect DMA map/unmap pairing, highmem kmap/kunmap paths, timeout completion, and request completion from IRQ-scheduled work.
