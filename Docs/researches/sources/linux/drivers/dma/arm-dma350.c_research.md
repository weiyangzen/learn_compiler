# Research: sources/linux/drivers/dma/arm-dma350.c

## Purpose
This file implements the dmaengine driver for Arm's DMA-350 controller. It supports memory-to-memory memcpy, optional hardware memset when channels support wrap/fill, per-channel IRQ-driven completion, and uses `virt-dma` to queue software descriptors represented as command arrays written directly into channel registers.

## Important APIs and data structures
- `struct d350`: controller-global state with the registered dmaengine device, discovered channel count, trigger count, and flexible array of channels.
- `struct d350_chan`: per-channel state containing a `virt_dma_chan`, MMIO base, dedicated IRQ, current descriptor pointer, software status/cookie/residue, transfer-size capabilities, and coherency/feature flags.
- `struct d350_desc`: queued descriptor containing a `virt_dma_desc`, a prebuilt command image, encoded transfer sizes, and the chosen transfer-size exponent.
- Preparation helpers: `d350_prep_memcpy()` and `d350_prep_memset()` build compact command arrays describing a single transfer.
- Runtime hooks: `d350_issue_pending()`, `d350_start_next()`, `d350_pause()`, `d350_resume()`, `d350_terminate_all()`, `d350_tx_status()`, `d350_alloc_chan_resources()`, and `d350_free_chan_resources()`.
- IRQ path: `d350_irq()` interprets completion/error bits, translates hardware AXI error causes into dmaengine result codes, completes the current cookie, and optionally starts the next descriptor.

## Control flow
`d350_probe()` maps the controller, verifies the DMA-350 implementer/product ID, reads build configuration registers to discover channel count, data width, address width, and trigger inputs, applies the DMA mask, and allocates a flexible `d350` object. It then initializes the dmaengine capability mask (`DMA_MEMCPY`, and optionally `DMA_MEMSET`), wires up the dmaengine methods, clears each channel, checks whether command-link support exists, captures per-channel IRQs and data-width capability, programs link attributes according to system coherency, and initializes `virt-dma` channels before registering the dmaengine device.

Descriptors are prepared in software only. `d350_prep_memcpy()` and `d350_prep_memset()` compute the best transfer-size exponent (`tsz`) allowed by address/length alignment and channel capability, derive low/high transfer counts, and populate the `command[]` array so `d350_start_next()` can later copy those fields into channel registers in a fixed order.

Submission and execution are conventional `virt-dma`: `vchan_tx_prep()` queues descriptors, `d350_issue_pending()` starts the next one when the channel is idle, and `d350_start_next()` removes the next descriptor from the queue, snapshots cookie/residue state, programs hardware registers from the command image, and writes `CH_CMD_ENABLE`.

Completion is per-channel IRQ driven. `d350_irq()` reads channel status, maps hardware error bits to dmaengine result codes and residue, acknowledges the status, completes the current descriptor, marks the channel `DMA_COMPLETE` or `DMA_ERROR`, and launches the next queued transfer when the interrupt was a normal done event.

## Dependencies
- Linux dmaengine core plus `virt-dma`.
- Platform MMIO and one IRQ per usable channel.
- DMA API for coherent-mask setup and coherency detection.
- OF match table for `arm,dma-350`.

## Integration points
- Registers a `platform_driver` named `arm-dma350`.
- Exposes a dmaengine device with `DMA_MEM_TO_MEM` direction only.
- Per-channel IRQ allocation is deferred to `device_alloc_chan_resources()`, so clients must allocate channel resources before transfers can complete.

## Risks
- The driver supports only memcpy and memset; slave/peripheral modes and trigger programming are not surfaced even though the hardware exposes trigger-related build flags.
- `d350_irq()` assumes `dch->desc` is valid whenever an interrupt fires; unexpected spurious interrupts during teardown would be hazardous.
- Residue reporting relies on rereading split `CH_XSIZE`/`CH_XSIZEHI` registers and assumes the current descriptor pointer remains valid while in progress.
- Channels without command-link support are skipped during initialization, but the dmaengine device still registers globally; correctness depends on `virt-dma` channel setup matching the subset actually usable.

## Test/build signals
- Build signals include `module_platform_driver(d350_driver)` and explicit product-ID validation against Arm DMA-350 registers.
- Runtime success signals are successful IIDR validation, per-channel IRQ lookup, `dma_async_device_register()`, and IRQ requests in `d350_alloc_chan_resources()`.
- Failure paths report unsupported hardware (`Not a DMA-350!`), missing channel IRQs, or dmaengine registration errors, and channel IRQ handlers surface AXI read/write faults through dmaengine result codes.
