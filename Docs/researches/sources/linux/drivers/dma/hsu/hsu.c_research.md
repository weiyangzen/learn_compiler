# Research: sources/linux/drivers/dma/hsu/hsu.c

## Purpose
This file implements the core High Speed UART DMA engine on top of Linux `virt-dma`. It owns channel programming, descriptor preparation, status accounting, pause/resume/terminate operations, and reusable probe/remove and IRQ helper APIs for transport-specific frontends.

## Important APIs/data structures
- Exported reusable APIs: `hsu_dma_get_status`, `hsu_dma_do_irq`, `hsu_dma_probe`, `hsu_dma_remove`.
- `struct hsu_dma`, `struct hsu_dma_chan`, and `struct hsu_dma_desc` from [hsu.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.h).
- Channel control helpers: `hsu_chan_disable`, `hsu_chan_enable`, `hsu_dma_chan_start`, `hsu_dma_stop_channel`, `hsu_dma_start_transfer`.
- Descriptor lifecycle: `hsu_dma_alloc_desc`, `hsu_dma_desc_free`, `hsu_dma_prep_slave_sg`.
- DMAEngine callbacks: `hsu_dma_issue_pending`, `hsu_dma_tx_status`, `hsu_dma_slave_config`, `hsu_dma_pause`, `hsu_dma_resume`, `hsu_dma_terminate_all`, `hsu_dma_free_chan_resources`, `hsu_dma_synchronize`.

## Control flow
- `hsu_dma_probe()` is the core initializer: allocate `struct hsu_dma`, derive channel count from MMIO span, allocate channel array, initialize each `virt_dma_chan`, assign direction by parity (even TX/mem-to-dev, odd RX/dev-to-mem), populate DMAEngine callbacks/capabilities, set max segment size, and register the DMAEngine device.
- Submission path: `hsu_dma_prep_slave_sg()` copies scatterlist DMA addresses/lengths into a new `hsu_dma_desc`, computes total length, and queues it through `vchan_tx_prep()`. `hsu_dma_issue_pending()` starts transfer if the queue is non-empty and no descriptor is active. `hsu_dma_start_transfer()` removes the next queued virt-dma descriptor and hands it to `hsu_dma_start_channel()`, which writes up to four hardware descriptor slots and enables channel operation.
- IRQ flow is intentionally split:
  - `hsu_dma_get_status()` reads and clears the channel status register, applies documented timeout errata handling, and returns whether the event is a pure timeout, a real completion/error, or invalid.
  - `hsu_dma_do_irq()` handles error or completion conditions, restarts partially-consumed multi-entry descriptors, or completes the cookie and chains the next queued transfer.
- Control operations: `hsu_dma_pause()` stops the channel and marks the active descriptor paused; `hsu_dma_resume()` re-enables it; `hsu_dma_terminate_all()` stops the channel, frees the active descriptor, drains the queued descriptors, and releases them outside the spinlock.
- `hsu_dma_remove()` unregisters the DMAEngine device and kills each virtual-channel tasklet.

## Dependencies
- Linux DMAEngine and `virt-dma` core.
- Public HSU chip wrapper definition from `<linux/dma/hsu.h>`.
- Register definitions and container helpers from [hsu.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.h).
- Transport-specific wrappers such as [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c) call the exported probe/IRQ helpers.

## Integration points
- Registers as a private DMAEngine slave provider with both `DMA_DEV_TO_MEM` and `DMA_MEM_TO_DEV`.
- Assumes the transport layer provides `struct hsu_dma_chip` with MMIO base, IRQ, and address span; `pci.c` is one such provider.
- The exported IRQ helpers let an external wrapper decide how to aggregate/route interrupts while keeping DMA-specific errata handling centralized.

## Risks
- Hardware exposes only four descriptor slots at a time, so long scatterlists are restarted in chunks; the logic depends on `desc->active` being kept consistent across interrupts.
- Timeout handling is errata-driven and sensitive to status-bit semantics; wrappers must call `hsu_dma_get_status()` before `hsu_dma_do_irq()`.
- Residue reporting is approximate to active hardware slots plus remaining SG entries, not byte-accurate in all transient states.
- Channel direction is hard-coded from index parity; any platform with a different wiring model would need a different frontend/core contract.

## Test/build signals
- Build success requires `DMA_VIRTUAL_CHANNELS`.
- Runtime success signals are `dma_async_device_register()` completion and the `"Found HSU DMA, %d channels"` log.
- The presence of exported symbols and no `module_*driver` macro indicates this file is meant to be reused by transport-specific modules and should link cleanly with [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c).
