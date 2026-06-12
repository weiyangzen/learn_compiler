# Research: sources/linux/drivers/mmc/host/wbsd.h

## Purpose

`wbsd.h` is the private hardware definition header for the Winbond W83L51xD SD/MMC driver. It defines Super-I/O configuration registers, SD/MMC port registers, bit masks, clock encodings, FIFO/DMA flags, response constants, DMA size, and the `struct wbsd_host` state consumed by `wbsd.c`.

## Important APIs/Data Structures

- Super-I/O config constants include `LOCK_CODE`, `WBSD_CONF_*`, `DEVICE_SD`, and `WBSD_PINS_*` values used for scan, validation, configuration, power, IRQ, DRQ, and card-detect pin setup.
- Port register constants include `WBSD_CMDR`, `WBSD_DFR`, `WBSD_EIR`, `WBSD_ISR`, `WBSD_FSR`, `WBSD_IDXR`, `WBSD_DATAR`, and `WBSD_CSR`.
- Interrupt masks cover card, FIFO threshold, CRC, timeout, program end, busy end, and transfer-complete bits in both enable and status form.
- FIFO, CSR, indexed-register, clock, setup, DMA, status, response, and CRC masks describe the hardware protocol used by the C file.
- `struct wbsd_host` is the central private object containing host/request state, SG cursors, DMA bounce buffer metadata, current clock and bus width, config/resource IDs, work items, and card-detect ignore timer.

## Control Flow

- This header has no executable control flow. Its constants are used by `wbsd.c` to unlock/configure the Super-I/O function, program the SD/MMC controller, interpret interrupts, move FIFO data, and track per-request state.
- The state fields in `struct wbsd_host` support the runtime flow from resource discovery, host initialization, MMC requests, interrupt bottom halves, and teardown.

## Dependencies

- Relies on kernel types already included by `wbsd.c`, such as `struct mmc_host`, `struct mmc_request`, `struct scatterlist`, `dma_addr_t`, `spinlock_t`, `work_struct`, and `timer_list`.
- It is private to the Winbond driver and should be kept aligned with the register access patterns in `wbsd.c`.

## Integration Points

- Included by `wbsd.c` to supply all controller register and bit definitions.
- The `WBSD_DMA_SIZE` value controls the maximum DMA bounce buffer size and is reflected in MMC host limits.
- `WBSD_FCARD_PRESENT` and `WBSD_FIGNORE_DETECT` flags are shared state between request, IOS, card-detect work, and timer paths.

## Risks

- Register and bit-mask mistakes in this header directly produce wrong port I/O operations in `wbsd.c`.
- `WBSD_DMA_SIZE` and FIFO constants encode hardware limits; changing them without corresponding driver logic would break DMA or PIO transfer accounting.
- `struct wbsd_host` layout is private but heavily shared across async paths, so field semantic changes would need lock and lifecycle review.

## Test/Build Signals

- Build signal is simple: `wbsd.c` must compile with this header on configurations that expose the relevant kernel types and optional PnP/PM paths.
- Runtime validation is indirect through `wbsd.c`: chip scan/configuration, interrupt decoding, FIFO/DMA transfer behavior, card-detect flags, and timer/workqueue behavior all exercise these definitions.
