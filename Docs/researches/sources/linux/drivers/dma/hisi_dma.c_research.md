# Research: sources/linux/drivers/dma/hisi_dma.c

## Purpose
This file implements a PCI DMAEngine driver for HiSilicon Kunpeng DMA hardware, supporting HIP08 and HIP09 register layouts. It exposes `DMA_MEMCPY`, manages per-queue submission/completion rings in coherent memory, configures MSI interrupts, and optionally creates debugfs register views.

## Important APIs/data structures
- Layout/queue detection helpers: `hisi_dma_get_reg_layout`, `hisi_dma_get_chan_num`, `hisi_dma_get_msi_num`, `hisi_dma_get_queue_base`.
- `struct hisi_dma_dev`: PCI device wrapper, DMAEngine device, queue register base, channel count/depth, and flexible-array channel table.
- `struct hisi_dma_chan`: `virt_dma_chan`, SQ/CQ pointers and DMA addresses, queue indices, queue number, status, and current descriptor pointer.
- `struct hisi_dma_desc`: wraps a queued `hisi_dma_sqe` with `virt_dma_desc`.
- Runtime helpers: queue enable/pause/mask/reset functions, `hisi_dma_init_hw_qp`, `hisi_dma_enable_qp`, `hisi_dma_disable_qp`.
- DMAEngine entry points: `hisi_dma_prep_dma_memcpy`, `hisi_dma_issue_pending`, `hisi_dma_tx_status`, `hisi_dma_terminate_all`, `hisi_dma_synchronize`, `hisi_dma_free_chan_resources`.
- PCI entry point: `hisi_dma_probe()`.

## Control flow
- `hisi_dma_probe()` identifies the register layout from PCI revision, enables the device, maps BAR2, sets a 64-bit DMA mask, sizes the flexible-array `hisi_dma_dev`, allocates MSI vectors, initializes the DMAEngine object, selects RC mode, applies hardware init quirks, enables hardware channels, registers a cleanup action, registers with DMAEngine, and optionally creates debugfs nodes.
- `hisi_dma_enable_hw_channels()` allocates per-channel coherent SQ/CQ memory, requests one IRQ per queue, then calls `hisi_dma_enable_qps()` to initialize every `virt_dma_chan`, hardware queue, and IRQ mask state.
- Submission path: `hisi_dma_prep_dma_memcpy()` allocates a software descriptor and fills source, destination, and length. `hisi_dma_issue_pending()` starts work when no transfer is active. `hisi_dma_start_transfer()` dequeues the next virt-dma descriptor, copies its SQE into the queue ring, stamps opcode/IRQ bits, updates the software tail, and writes the hardware SQ tail pointer.
- Completion path: `hisi_dma_irq()` reads the current CQ entry for the channel, advances CQ head, updates hardware head pointer, and either completes the cookie plus chains the next transfer on success or logs an error on failure.
- Teardown path: `hisi_dma_free_chan_resources()` resets the queue pair, frees queued descriptors via virt-dma, clears SQ/CQ memory, and resets indices/status. `hisi_dma_disable_hw_channels()` disables all QPs and kills their tasklets via the registered cleanup action.

## Dependencies
- PCI and DMAEngine core APIs, especially `virt-dma`.
- Coherent DMA allocation via `dmam_alloc_coherent`.
- `readl_relaxed_poll_timeout()` for queue FSM polling.
- Optional debugfs APIs under `CONFIG_DEBUG_FS`.

## Integration points
- Binds to Huawei PCI device id `0xa122`.
- Registers as a DMAEngine provider with `DMA_MEMCPY` only and `directions = BIT(DMA_MEM_TO_MEM)`.
- Internal queue/register behavior differs by HIP08 vs HIP09; this file centralizes that split so clients see one DMAEngine interface.
- Debugfs exposes both common and per-channel register sets using `dma_dev.dbg_dev_root` if available from the DMAEngine core.

## Risks
- IRQ completion path trusts the current CQ entry and only checks `STATUS_MASK == STATUS_SUCC`; deeper error decoding is absent.
- Queue reset/disable logic uses short polling timeouts and `WARN_ON(1)` on timeout, which can surface hardware stalls noisily.
- The driver uses one interrupt per queue and a fixed queue depth of 1024, so resource pressure is significant on HIP08 with 30 channels and 32 MSIs.
- `hisi_dma_tx_status()` returns only `dma_cookie_status()` and does not compute residue.
- Layout selection depends solely on PCI revision, so unsupported future revisions will fail probe.

## Test/build signals
- Build wiring is self-contained through `module_pci_driver(hisi_dma_pci_driver)`.
- Successful bring-up requires BAR2 mapping, MSI allocation, coherent SQ/CQ allocation, per-queue IRQ requests, and `dmaenginem_async_device_register()` success.
- Debugfs support is a secondary validation signal: successful register directory creation indicates queue metadata and `dbg_dev_root` plumbing are intact.
