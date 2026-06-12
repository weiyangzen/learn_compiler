# Research: sources/linux/drivers/dma/dma-jz4780.c

## Purpose
This file implements the Ingenic JZ47xx/JZ4780/XBurst-family DMA controller as a DMAEngine provider. It supports memory copy, slave scatter-gather, and cyclic DMA across a family of related SoCs with variant-specific channel counts and power-management quirks.

## Important APIs/data structures
- `struct jz4780_dma_dev`: controller-wide DMAEngine device containing MMIO bases, clock, IRQ, SoC variant data, reserved-channel mask, and a flex-array of channels.
- `struct jz4780_dma_chan`: per-channel `virt-dma` state, descriptor pool, transfer-type routing, saved slave config, and currently running descriptor/index.
- `struct jz4780_dma_desc`: software descriptor holding a DMA pool block of hardware descriptors, transaction type, transfer-type selector, and last status bits.
- `struct jz4780_dma_hwdesc`: hardware descriptor format with command, source, destination, and transfer count/next offset.
- `struct jz4780_dma_soc_data`: per-compatible SoC feature table with channel count, max transfer size order, and behavior flags.
- `jz4780_dma_begin()`, `jz4780_dma_chan_irq()`, `jz4780_dma_irq_handler()`: start/completion logic.

## Control flow
- `jz4780_dma_probe()` requires DT, fetches variant data from the match table, allocates the controller and channels, maps channel and control register windows, enables the clock, reads optional reserved-channel DT state, sets DMAEngine capabilities/callbacks, enables the controller globally, initializes `virt-dma` channels, applies a documented channel-1 enable/disable quirk to make channel 0 reliable on some SoCs, requests the IRQ, registers the DMAEngine device, and registers OF DMA translation.
- `jz4780_dma_alloc_chan_resources()` creates a per-channel DMA pool sized for one descriptor block page.
- Prep functions allocate descriptor blocks and fill hardware descriptors:
  - `jz4780_dma_prep_slave_sg()` creates one hardware descriptor per SG entry, optionally hardware-linking them unless the SoC breaks links.
  - `jz4780_dma_prep_dma_cyclic()` creates one descriptor per period and links them in a ring.
  - `jz4780_dma_prep_dma_memcpy()` creates a single auto-transfer descriptor.
- `jz4780_dma_setup_hwdesc()` derives transfer size/width fields from DMA slave configuration, address alignment, length, and max burst, intentionally degrading to smaller transfer units rather than rejecting marginal cases.
- `jz4780_dma_issue_pending()` starts a queued descriptor if the channel is idle by calling `jz4780_dma_begin()`.
- `jz4780_dma_begin()` either pulls the next queued `virt-dma` descriptor or advances within an existing degraded cyclic descriptor sequence, enables per-channel clocking if required, programs transfer type and DTC, writes the current descriptor address, triggers descriptor fetch, and enables the channel.
- IRQ flow reads the global pending bitmap, services each active channel via `jz4780_dma_chan_irq()`, clears controller halt/address-error status, and acknowledges the interrupt bitmap.
- `jz4780_dma_chan_irq()` captures channel status, reports address/halt errors, performs cyclic callbacks and restart, completes non-cyclic cookies when transfer-terminated bits arrive, or resumes the channel for false-positive interrupts.
- `jz4780_dma_tx_status()` computes residue from queued or current descriptors using the saved transfer shift and current DTC register.

## Dependencies
- DMAEngine core, local `"dmaengine.h"` helpers, and `virt-dma`.
- Clock framework, DMA pools, OF DMA controller registration, IRQs, and MMIO access.
- SoC-specific behavior comes from the local `jz4780_dma_soc_data` tables rather than external metadata.

## Integration points
- Platform driver `jz4780-dma` matches a wide set of Ingenic compatibles from JZ4740 through X1830.
- OF translation `jz4780_of_dma_xlate()` supports two-cell or three-cell specs carrying transfer-type selectors and optionally a fixed reserved channel number.
- Reserved-channel handling lets peripherals ask for a specific channel only if the DT marks it reserved.
- Uses `dmaenginem_async_device_register()` so DMAEngine registration is devm-managed even though IRQ and clock handling are not.

## Risks
- Error paths in prep functions call `jz4780_dma_desc_free(&jzchan->desc->vdesc)` on failure before `jzchan->desc` is set, which appears unsafe and likely should free the newly allocated `desc` instead.
- `jz4780_dma_tx_status()` dereferences `jzchan->desc` in the `else if (cookie == jzchan->desc->vdesc.tx.cookie)` branch without a preceding null check.
- The cyclic callback workaround de-links descriptors to emulate per-period interrupts, which changes hardware behavior significantly and increases IRQ load.
- Variant flags such as `JZ_SOC_DATA_BREAK_LINKS` and legacy control-window assumptions are critical; a wrong compatible string would materially change behavior.

## Test/build signals
- Probe logs a successful initialization message and emits explicit errors for missing DT, missing clock, invalid memory resources, or failed OF controller registration.
- The file includes a large SoC match table, which is the clearest build/runtime matrix for supported variants.
- `max_sg_burst` is set to `JZ_DMA_MAX_DESC`, and segment size is clamped to 24-bit transfer-count safety, both of which are useful validation properties for clients.
