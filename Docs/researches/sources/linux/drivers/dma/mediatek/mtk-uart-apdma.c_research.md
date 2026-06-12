# Research: sources/linux/drivers/dma/mediatek/mtk-uart-apdma.c

## Purpose
This file implements MediaTek UART APDMA as a slave DMA engine for UART RX/TX ring buffers. It manages one descriptor at a time per virtual channel and programs a VFF-style hardware FIFO/ring interface rather than a generic scatter/gather DMA engine.

## Important APIs/data structures
- `struct mtk_uart_apdmadev`: top-level dmaengine device with clock, DMA mask capability, and `support_ext_addr` flag for 33+ bit addressing.
- `struct mtk_chan`: per-channel state containing `virt_dma_chan`, cached `dma_slave_config`, current descriptor pointer, direction, MMIO base, IRQ, and RX residue status.
- `struct mtk_uart_apdma_desc`: descriptor carrying buffer DMA address and available length.
- Key helpers: `mtk_uart_apdma_start_tx()`, `mtk_uart_apdma_start_rx()`, TX/RX interrupt handlers, `mtk_uart_apdma_chan_complete_handler()`.
- dmaengine entry points: alloc/free resources, slave config, prep slave SG, issue_pending, tx_status, pause, terminate_all.

## Control flow
- Probe allocates the controller object, fetches the clock, derives the DMA address bit width from DT match data, sets the coherent DMA mask, fills out dmaengine ops, reads optional `dma-requests`, maps one resource and IRQ per request channel, enables runtime PM, registers the async device, and registers the OF DMA controller.
- `mtk_uart_apdma_alloc_chan_resources()` powers up the device, resets channel state, waits for `VFF_EN` to clear, requests the per-channel IRQ, optionally clears the upper address register, and drops the runtime PM reference with `pm_runtime_put_noidle()`.
- `mtk_uart_apdma_prep_slave_sg()` only accepts slave directions and `sglen == 1`; it creates a descriptor that points directly at the UART ring buffer.
- `mtk_uart_apdma_issue_pending()` starts the next queued descriptor if the channel is idle, dispatching to RX or TX start logic based on the stored direction.
- TX start logic initializes VFF registers lazily, enables the channel, advances the write pointer, enables interrupts, and may trigger `VFF_FLUSH` to start movement.
- RX start logic similarly initializes the VFF ring, enables RX interrupts, and enables the channel.
- IRQs are strictly per channel. `mtk_uart_apdma_irq_handler()` locks the VC, runs RX or TX completion handling, completes the current cookie, and releases the lock.
- `mtk_uart_apdma_terminate_all()` flushes and stops the hardware ring with polling, clears interrupt state, synchronizes the IRQ, extracts all queued descriptors from virt-dma, and frees them.
- Remove unregisters OF DMA control, kills channels/tasklets via `mtk_uart_apdma_free()`, unregisters dmaengine, and disables runtime PM. Suspend/resume and runtime PM only gate the clock.

## Dependencies
- Linux dmaengine plus virt-dma.
- Device tree, OF DMA controller support, and MediaTek UART 8250 support (`SERIAL_8250_MT6577` via Kconfig).
- Runtime PM and a device clock.
- Hardware-specific VFF register semantics and per-channel MMIO/IRQ resources.

## Integration points
- DT match table covers `"mediatek,mt6577-uart-dma"`, `"mt6795-uart-dma"`, `"mt6835-uart-dma"`, and `"mt6985-uart-dma"`, with the `.data` field encoding DMA address width.
- Registers as a slave DMA provider with 1-byte source/destination bus widths and directions `DMA_DEV_TO_MEM` plus `DMA_MEM_TO_DEV`.
- Clients obtain channels by numeric ID through `of_dma_xlate_by_chan_id`.
- Tightly coupled to UART ring-buffer usage: the implementation assumes a single SG entry and uses `src_port_window_size` or `dst_port_window_size` from `dma_slave_config`.

## Risks
- The engine only supports `sglen == 1`; clients expecting multi-segment SG DMA will fail at prep time.
- Resource management is unusual: alloc resources resumes runtime PM, requests IRQs, then calls `pm_runtime_put_noidle()` rather than a balanced suspend path, so later lifecycle assumptions need care.
- RX residue is computed from ring pointers and cached in `rx_status`; incorrect wrap handling would misreport progress.
- Termination relies on short poll timeouts for flush/stop; persistent hardware busy states log debug status but do not provide stronger recovery.
- The implementation stores current direction in the channel object, so concurrent TX/RX use of one logical channel is not supported.

## Test/build signals
- Built under `CONFIG_MTK_UART_APDMA`.
- Build requires `OF` and `SERIAL_8250_MT6577`, which is a strong subsystem integration signal.
- Runtime health signals include successful per-channel IRQ requests, correct DMA mask setup from DT match data, and the absence of `Enable RX/TX fail` or stop/flush timeout errors.
- Good tests include UART TX and RX with DMA enabled, termination during active transfer, 32-bit versus extended-address variants, and residue checks on partially filled RX rings.
