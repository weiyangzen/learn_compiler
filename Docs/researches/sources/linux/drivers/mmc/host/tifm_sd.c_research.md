# Research: sources/linux/drivers/mmc/host/tifm_sd.c

## Purpose

`tifm_sd.c` implements an MMC/SD driver for TI FlashMedia sockets. It plugs into the `tifm` bus, exposes one MMC host, supports 4-bit SD, handles command/response sequencing, FIFO PIO, socket DMA with a bounce buffer, card status interrupts, request timeout/eject recovery, and basic PM reinitialization.

## Important APIs and Data Structures

- `struct tifm_sd` is the per-host state: socket pointer, eject/open-drain/DMA flags, command phase flags, clock divider, timeout, finish work, timer, active request, SG position, block position, bounce SG, and bounce data buffer.
- Module parameters `no_dma` and `fixed_timeout` control DMA use and data timeout programming.
- `tifm_sd_ops` exposes `.request`, `.set_ios`, and `.get_ro`.
- Socket callbacks `tifm_sd_card_event()` and `tifm_sd_data_event()` are installed into `struct tifm_dev`.
- `tifm_sd_id_tbl` matches `TIFM_TYPE_SD`; registration uses `tifm_register_driver()`/`tifm_unregister_driver()`.

## Control Flow

Probe verifies the socket is occupied, allocates an MMC host, initializes finish work and a request timer, sets MMC caps and request limits, installs socket data/card event callbacks, initializes the controller, and registers the host. Controller initialization resets the MMC/SD block, programs default clock/power, issues an initialize/abort command, clears status, and enables command/data/error interrupts.

`tifm_sd_request()` rejects ejected or overlapping requests, chooses DMA unless disabled or the block size is not a power of two, programs data timeout and block registers, maps the bounce buffer and request scatterlist for DMA or enables FIFO interrupts for PIO, stores the active request, starts the timeout timer, turns on the LED, and writes the command. Card and data event callbacks run under the socket lock. They update command/data/stop phase flags, map hardware error bits to MMC errors, move PIO FIFO data, queue additional DMA chunks, and call `tifm_sd_check_status()` to decide when the request can finish.

Completion is deferred to `tifm_sd_end_cmd()` on `system_bh_wq`. It deletes the timer, clears the active request, disables PIO interrupts or unmaps DMA, computes `bytes_xfered` from remaining hardware block/length counters, turns off the LED, and calls `mmc_request_done()`. The timer path calls `tifm_eject()` after a long non-response.

## Dependencies

- TI FlashMedia bus APIs and socket registers from `linux/tifm.h`.
- Linux MMC host APIs, highmem local mappings, scatterlists, workqueues, timers, module parameters, and MMIO accessors.
- System bottom-half workqueue for request completion outside interrupt context.

## Integration Points

- The driver is a `tifm_driver`, not a platform/PCI driver; a parent TI FlashMedia controller supplies sockets and dispatches data/card events.
- `sock->card_event` and `sock->data_event` are the interrupt integration hooks.
- `tifm_map_sg()` and `tifm_unmap_sg()` mediate DMA mapping for the socket.
- The driver reports write protect via the socket present-state register and does not provide a custom card-detect MMC op.

## Risks

- Request progress is encoded in a compact `cmd_flags` state machine; stop-command, busy, DMA, FIFO, and error paths can easily double-complete or stall if reordered.
- DMA uses a single-block bounce buffer for odd residual/block-boundary cases; `DATA_CARRY` paths need careful map/unmap and byte-count handling.
- Timeout recovery ejects the socket rather than locally resetting and retrying the request.
- The fixed one-second request timeout is exposed through `max_busy_timeout`, but it does not honor per-command busy timeouts.
- PIO FIFO access packs two bytes per 32-bit register access and preserves carry bytes across calls, which is sensitive to odd lengths.

## Test and Build Signals

- Build requires the TI FlashMedia bus core and MMC host support.
- Runtime diagnostics include reset/probe failure logs, scatterlist map failures, timeout/eject messages, and debug traces for command, data, DMA, and flags.
- Tests should cover DMA and `no_dma` PIO modes, non-power-of-two block sizes, read and write transfers, odd residual bounce cases, stop-command handling, card removal during an active request, timer timeout, write-protect reporting, suspend/resume reinitialization, and module parameter behavior.

