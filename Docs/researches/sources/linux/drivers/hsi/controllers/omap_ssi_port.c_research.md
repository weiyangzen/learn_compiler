# Research: sources/linux/drivers/hsi/controllers/omap_ssi_port.c

## Purpose
This file implements per-port operation for the OMAP SSI HSI controller. It provides the HSI port callbacks for setup, async transfer, flush, wake-line start/stop, and release; manages PIO and GDD-backed transfers; handles port and wake IRQs; creates HSI clients from DT; and saves/restores port context for runtime PM.

## Important APIs/Data Structures
- HSI port callbacks installed in probe: `ssi_async()`, `ssi_setup()`, `ssi_flush()`, `ssi_start_tx()`, `ssi_stop_tx()`, and `ssi_release()`.
- Transfer queues in `struct omap_ssi_port`: per-channel `txqueue` and `rxqueue`, `brkqueue` for frame-mode breaks, and `errqueue` serviced by `ssi_process_errqueue()`.
- DMA helpers `ssi_claim_lch()`, `ssi_start_dma()`, and `ssi_cleanup_gdd()` use controller-level `gdd_trn` logical-channel slots.
- PIO helpers `ssi_start_pio()`, `ssi_pio_complete()`, and `ssi_transfer()` service short or DMA-unavailable messages through SST/SSR buffer registers.
- IRQ handlers `ssi_pio_thread()` and `ssi_wake_thread()` process data, break, error, and CAWAKE transitions.
- Runtime PM helpers save/restore SYS MPU interrupt enable, SST/SSR frame/channel/mode/divisor/timeout context.

## Control Flow
- Port probe finds the first uninitialized HSI port in the parent controller, obtains the required CAWAKE GPIO, allocates `struct omap_ssi_port`, maps `tx` and `rx` resources, requests the data IRQ and wake IRQ, initializes queues/locks/work, enables autosuspend runtime PM, adds debugfs, and calls `hsi_add_clients_from_dt()`.
- `ssi_setup()` programs SST and SSR into sleep, writes frame size, divisor, channel count, arbitration, timeout, and modes from the HSI client configuration, updates shadow context, and flushes break waits when leaving frame mode.
- `ssi_async()` rejects multi-entry scatterlists, handles break-frame messages specially, queues normal reads/writes by channel, and starts the head transfer.
- `ssi_start_transfer()` chooses GDD DMA for single-entry messages larger than one word when a logical channel is free; otherwise it arms PIO interrupts.
- PIO IRQ handling loops while enabled status bits remain, completing TX/RX words, breaks, and errors. Completed messages are removed, callbacks are invoked outside the lock, and the next queued transfer is started.
- Wake IRQ transitions hold or release runtime PM references, mirror wake state for the temporary wake-test mode, and emit HSI port events.
- Release/flush paths stop DMA, clear hardware buffers and interrupt masks, remove queued messages, release runtime PM references, and return the port to sleep when the final client releases it.

## Dependencies
- Depends on the OMAP SSI controller structures and register definitions in `omap_ssi.h` and `omap_ssi_regs.h`.
- Uses HSI core callback contracts, runtime PM, pinctrl PM states, GPIO descriptors, IRQ threading, DMA mapping, scatterlist helpers, delayed work, spinlocks, and debugfs.
- Requires platform resources named `tx` and `rx`, a primary port IRQ, and a `ti,ssi-cawake` GPIO.

## Integration Points
- Registered as `ssi_port_pdriver` by the controller core module init.
- Supplies the hardware callbacks invoked by HSI clients through `hsi_setup()`, `hsi_async()`, `hsi_start_tx()`, `hsi_stop_tx()`, `hsi_flush()`, and `hsi_release_port()`.
- Calls `hsi_event()` on wake transitions and `hsi_add_clients_from_dt()` to populate client devices below the port.
- Shares GDD completion state with `omap_ssi_core.c`, which completes DMA and rearms per-port interrupts.

## Risks
- Multi-entry scatter-gather is explicitly unimplemented (`-ENOSYS`), even though upper layers can allocate multi-entry HSI messages.
- Runtime PM reference accounting differs for PIO writes, DMA reads, DMA writes, wake-line holds, and wake-test mode; imbalance can leave clocks stuck on or off.
- Several paths invoke message callbacks after dropping locks and then restart queues, so callbacks must not assume the queue state is unchanged.
- Error handling cancels all read DMA and PIO reads on the port; one channel's SSR error can affect other pending reads.
- Wake IRQ setup treats `enable_irq_wake()` failure as the return value even after request success, which can make probe fail late.

## Test/Build Signals
- Successful probe logs the initialized SSI port ID and creates HSI clients from the port DT node.
- Debugfs `regs` and `sst/divisor` entries validate register access when enabled.
- Runtime signals include correct CAWAKE START/STOP events, PIO interrupt progress, GDD completion handoff from the core file, and clean autosuspend/resume with restored mode/divisor.
