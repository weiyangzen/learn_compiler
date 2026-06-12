# Research: sources/linux/drivers/mmc/host/wbsd.c

## Purpose

`wbsd.c` is a legacy Winbond W83L51xD SD/MMC host driver. It supports both PnP discovery and manual platform-device configuration, exposes an MMC host, programs Super-I/O configuration registers and port I/O registers, and transfers data through either ISA DMA or PIO FIFO fallback.

## Important APIs/Data Structures

- `struct wbsd_host` is defined in `wbsd.h` and stores the MMC host, lock, request state, accumulated ISR bits, SG traversal state, optional ISA DMA buffer, clock/bus-width state, Super-I/O config metadata, resource assignments, work items, and card-detect ignore timer.
- `wbsd_ops` implements MMC `.request`, `.set_ios`, and `.get_ro`.
- Module parameters select non-PnP mode and resources: `nopnp`, `io`, `irq`, and `dma`.
- PnP matching uses `pnp_dev_table`; non-PnP mode registers a platform driver and synthetic platform device.
- Helper functions wrap indexed register access, Super-I/O config unlocking/locking, DMA setup, FIFO draining/filling, and response decoding.

## Control Flow

- Module init registers the PnP driver unless `nopnp` is set; manual mode registers a platform driver and adds a platform device using module-parameter resources.
- `wbsd_init()` allocates the MMC host, scans for known chip IDs, requests I/O/IRQ/DMA resources, configures or validates the Super-I/O function, initializes the SD/MMC block, and calls `mmc_add_host()`.
- `wbsd_request()` locks with BH disabled, rejects missing-card requests, validates data opcodes against the controller-supported data-command list, prepares data if present, sends the command, and either returns for asynchronous data completion or completes immediately.
- `wbsd_prepare_data()` programs timeouts, block sizes with CRC overhead, resets FIFO, and selects DMA or FIFO operation. DMA copies write SG data into a 64 KiB ISA-safe bounce buffer; FIFO initializes SG walking and thresholds.
- `wbsd_send_command()` writes command/index bytes, waits for card traffic to settle, interprets accumulated ISR bits for card removal/timeout/CRC, and decodes short or long responses.
- Interrupts accumulate status in `host->isr` and queue bottom-half work: card change, FIFO service, CRC error, timeout, or transfer complete.
- Bottom-half work handles card insertion/removal and `mmc_detect_change()`, PIO FIFO movement, data error setting, and final data completion through `wbsd_finish_data()`.
- Remove/shutdown removes the MMC host, optionally powers off manually configured hardware, releases DMA/IRQ/I/O resources, and deletes the ignore timer.

## Dependencies

- Kernel MMC, PnP, platform-driver, port I/O, ISA DMA, scatterlist, workqueue, timer, and PM APIs.
- Uses `system_bh_wq` and `system_bh_highpri_wq` for interrupt bottom halves.
- Depends on register and host-state definitions from `wbsd.h`.
- DMA mode requires a 64 KiB, 64 KiB-aligned, below-16 MiB buffer suitable for ISA DMA.

## Integration Points

- Registers as a PnP driver when `CONFIG_PNP` and `nopnp=0`.
- Registers as a platform driver/device when manual resource mode is selected.
- Integrates with MMC core through `mmc_add_host()`, `mmc_request_done()`, `mmc_detect_change()`, and `mmc_host_ops`.
- Optional PM hooks power off/reconfigure the chip across suspend/resume for platform and PnP paths.

## Risks

- The driver uses port I/O polling and an accumulated ISR byte; missing or reordered interrupt bits can affect command response error reporting.
- FIFO mode contains hardware workarounds for unreliable FIFO threshold interrupts and schedules additional FIFO work proactively.
- DMA setup has strict ISA constraints and calls `BUG_ON(1)` if a supposedly valid DMA allocation violates alignment/address rules.
- Card-detect ignore handling during DAT3 high chip-select mode is timing-sensitive and can defer real card changes.
- Request completion unlocks around `mmc_request_done()` and then relocks, so caller context and workqueue paths must preserve lock state.

## Test/Build Signals

- Build coverage should include `CONFIG_PNP`, no-PnP platform mode, `CONFIG_PM`, and both DMA and FIFO paths where the architecture supports ISA DMA.
- Runtime test signals include chip ID scan, resource allocation logs, card insertion/removal, reads/writes in DMA and FIFO modes, CRC and timeout interrupts, and manual `nopnp=1 io=... irq=... dma=...` configuration.
- Specific regressions to test are unsupported data opcodes returning `-EINVAL`, removal during transfer returning `-ENOMEDIUM`, write-protect reporting, and suspend/resume resource restoration.
