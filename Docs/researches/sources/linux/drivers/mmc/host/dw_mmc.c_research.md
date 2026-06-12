# Research: sources/linux/drivers/mmc/host/dw_mmc.c

## Purpose

Implements the common Synopsys DesignWare Multimedia Card Interface host driver. It owns MMC host operations, command/data state machines, DMA and PIO transfer engines, interrupts, timeouts, tuning delegation, power/clock setup, debugfs, runtime PM, and exported probe/remove APIs used by platform and PCI glue drivers.

## Important APIs and Data Structures

- `struct idmac_desc` and `struct idmac_desc_64addr` model internal DMA descriptors for 32-bit and 64-bit address modes.
- `dw_mci_alloc_host()`, `dw_mci_probe()`, `dw_mci_remove()`, `dw_mci_runtime_suspend()`, and `dw_mci_runtime_resume()` are exported integration APIs.
- `dw_mci_ops` implements MMC host operations including request, pre/post DMA mapping, `set_ios`, card detect/write-protect, hardware reset, SDIO IRQ, tuning, busy check, voltage switching, and HS400 tuning preparation.
- `dw_mci_dma_ops` implementations cover internal IDMAC and external DMAengine modes.
- The state machine uses states such as `STATE_IDLE`, `STATE_SENDING_CMD`, `STATE_SENDING_DATA`, `STATE_DATA_BUSY`, `STATE_SENDING_STOP`, `STATE_DATA_ERROR`, and CMD11 voltage-switch states.
- Events include `EVENT_CMD_COMPLETE`, `EVENT_XFER_COMPLETE`, `EVENT_DATA_COMPLETE`, and `EVENT_DATA_ERROR`.

## Control Flow

Probe parses device properties and vendor callbacks, enables BIU/CIU clocks, performs optional reset, runs vendor init, sets timers/locks/fault injection, detects FIFO/data width, initializes DMA or PIO, clears/enables interrupts, sets timeout and FIFO thresholds, selects FIFO register offset by version, requests IRQ, initializes the MMC host, and enables card detect.

Requests enter `dw_mci_request()`, which checks card presence, records `host->mrq`, and starts either SBC or the main command through `dw_mci_start_request()`. Command preparation encodes response/data/stop/voltage-switch flags. Data submission tries DMA via `dw_mci_submit_data_dma()` and falls back to PIO with scatterlist mapping iterators and FIFO interrupts.

The IRQ handler acknowledges command, data, FIFO, card-detect, SDIO, voltage-switch, and IDMAC interrupts. It stores status bits and queues `dw_mci_work_func()`, which advances the request state machine, completes commands/data, sends stop/abort commands, resets on errors, and calls `mmc_request_done()`. Timer handlers synthesize command/data timeouts if interrupts do not arrive.

## Dependencies

The driver depends on MMC core, DMA mapping and DMAengine, clocks, reset controls, regulators, OF/device properties, runtime PM, debugfs, fault injection, timers/workqueues, scatterlist iterators, and register/macros from `dw_mmc.h`.

## Integration Points

Bus glue drivers allocate and initialize `struct dw_mci`, set resources/IRQs/driver data, then call `dw_mci_probe()`. Vendor-specific behavior is injected through `struct dw_mci_drv_data` callbacks for parse/init/set_ios/tuning/voltage/timeout/hardware reset. The MMC core interacts through `dw_mci_ops`; platform and PCI remove/PM paths call the exported cleanup and PM functions.

## Risks

The request state machine is concurrency-sensitive: IRQ, timers, DMA callbacks, and bottom-half work coordinate through two spinlocks and event bits. DMA fallback requires correct host-cookie transitions and unmapping. FIFO PIO paths handle unaligned and partial words across 16/32/64-bit widths, which is easy to regress. Vendor callbacks can alter clocks, timeouts, quirks, and FIFO behavior, so common code must tolerate SoC-specific differences. This source snapshot contains nonstandard allocation helpers such as `kzalloc_obj()` and duplicated debugfs response fields; build context should confirm these are expected in this repository.

## Test and Build Signals

Build coverage should include platform and PCI users, internal IDMAC, external DMAengine, PIO fallback, 32-bit and 64-bit DMA address modes, debugfs, fault injection, runtime PM, and vendor callback variants. Runtime signals include version/fifo/width probe logs, bus speed logs, request completion without stuck timers, clean fallback to PIO, SDIO IRQ delivery, CMD11 voltage switching, and suspend/resume restoring interrupts, FIFOTH, clocks, DMA, and card detect.
