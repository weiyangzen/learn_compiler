# Research: sources/linux/drivers/dma/dw-edma/dw-edma-core.c

## Purpose
- Implements the common DesignWare eDMA DMA Engine core: descriptor allocation, transfer construction, queue management, interrupt dispatch, channel setup, and device registration.
- Abstracts backend-specific register handling behind `struct dw_edma_core_ops` so the same logic can drive eDMA v0 and HDMA v0 hardware.

## Important APIs/Data Structures
- Descriptor state is modeled by `struct dw_edma_desc`, `struct dw_edma_chunk`, and `struct dw_edma_burst`, with helpers `dw_edma_alloc_desc()`, `dw_edma_alloc_chunk()`, `dw_edma_alloc_burst()`, and matching free paths.
- Transfer setup funnels through `dw_edma_device_transfer()` and the public DMA Engine prep callbacks for scatter-gather, cyclic, and interleaved transfers.
- Runtime control uses `dw_edma_device_config()`, `dw_edma_device_issue_pending()`, `dw_edma_device_pause()`, `dw_edma_device_resume()`, `dw_edma_device_terminate_all()`, and `dw_edma_device_tx_status()`.
- Probe/removal and IRQ setup are handled by `dw_edma_irq_request()`, `dw_edma_channel_setup()`, `dw_edma_probe()`, and `dw_edma_remove()`.

## Control Flow
- `dw_edma_probe()` selects the backend core ops, computes available read/write channels, disables the hardware into a known state, requests IRQs, allocates the emulated doorbell IRQ if supported, then registers DMA channels and callbacks.
- DMA clients first configure channels through `dw_edma_device_config()`, which validates HDMA non-LL mode settings and marks the channel configured.
- Prep callbacks build a `dw_edma_transfer`, which `dw_edma_device_transfer()` expands into linked chunks and bursts, translating channel direction and PCIe address semantics before enqueueing through `virt-dma`.
- `dw_edma_device_issue_pending()` starts idle channels by calling `dw_edma_start_transfer()`, which hands the next chunk to the backend `start()` op and advances descriptor accounting.
- Interrupt flow enters through common/read/write IRQ wrappers, dispatches to backend status decoders, and finishes in `dw_edma_done_interrupt()` or `dw_edma_abort_interrupt()` to advance, pause, stop, or complete descriptors.

## Dependencies
- Depends on DMA Engine core APIs, `virt-dma`, IRQ core APIs, MSI metadata, DMA interleaved templates, and the local backend implementations in `dw-edma-v0-core.c` and `dw-hdma-v0-core.c`.
- Consumes platform-provided `struct dw_edma_chip` resources including register base, linked-list regions, data regions, IRQ vectors, and optional PCI address translation.
- Uses optional interrupt-emulation support through `irq_alloc_desc()`, an `irq_chip`, and backend-specific doorbell-ack hooks.

## Integration Points
- Exposes the DMA Engine device consumed by client drivers through slave-SG, cyclic, and interleaved APIs.
- Delegates all hardware-programming specifics to `dw->core`, allowing one logic layer to cover both legacy/unroll eDMA and native HDMA backends.
- Interacts with the PCIe front-end through `dw_edma_probe()` / `dw_edma_remove()` and the chip ops callbacks for IRQ vector lookup and PCI address translation.
- Debugfs is enabled indirectly through `dw_edma_core_debugfs_on()` once channel setup succeeds.

## Risks
- Descriptor lifetime is intricate: chunks and bursts are freed progressively as hardware advances, so any accounting bug can leak memory or free a still-live list entry.
- Direction semantics differ for local versus remote devices, and channel-direction validation is strict; regressions here can silently swap DEV_TO_MEM and MEM_TO_DEV behavior.
- Pause/stop behavior is state-machine driven through `request` and `status`; missed interrupts or false BUSY states are explicitly handled but remain fragile.
- The emulated IRQ path is subtle because shared interrupts may assert without DONE/ABORT bits, requiring backend-specific deassert logic to stay correct.

## Test/Build Signals
- Build success confirms alignment with DMA Engine, `virt-dma`, MSI, and IRQ APIs.
- Runtime signals include debug logs for linked-list sizing, MSI programming, probe channel counts, and error messages for invalid config or transfer setup.
- Strong regression coverage includes SG/cyclic/interleaved transfers, HDMA non-LL mode, stop/pause/resume sequencing, MSI and shared IRQ routing, and remote PCIe address translation cases.
