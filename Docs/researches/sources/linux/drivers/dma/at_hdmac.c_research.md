# Research: sources/linux/drivers/dma/at_hdmac.c

## Purpose
This file implements the dmaengine driver for the Atmel AHB DMA Controller (HDMAC/DMAC) used on several AT91 SoCs. It supports memcpy, interleaved memory transfers, memset, memset over scatterlists, slave scatter-gather, cyclic slave transfers, suspend/resume handling, and descriptor-based completion using `virt-dma`.

## Important APIs and data structures
- `struct at_dma`: controller-global state with the dmaengine registration, MMIO base, clock, saved interrupt mask, channel mask, and DMA pools for LLIs and temporary memset buffers.
- `struct at_dma_chan`: per-channel state containing a `virt_dma_chan`, channel register base, peripheral/memory interface selection, saved suspend state, cached `dma_slave_config`, and current descriptor pointer.
- `struct at_desc`: software descriptor with `virt_dma_desc`, total transfer length, flexible-array list of `struct atdma_sg`, optional picture-in-picture stride metadata, and optional temporary memset buffer ownership.
- `struct at_lli`: the hardware linked-list item written to the DMA engine.
- Preparation paths: `atc_prep_dma_memcpy()`, `atc_prep_dma_interleaved()`, `atc_prep_dma_memset()`, `atc_prep_dma_memset_sg()`, `atc_prep_slave_sg()`, and `atc_prep_dma_cyclic()`.
- Runtime hooks: `atc_issue_pending()`, `atc_tx_status()`, `atc_pause()`, `atc_resume()`, `atc_terminate_all()`, `atc_alloc_chan_resources()`, and `atc_free_chan_resources()`.
- Completion/error paths: `at_dma_interrupt()`, `atdma_handle_chan_done()`, `atc_handle_error()`, and residue helpers `atc_get_residue()` / `atc_get_llis_residue()`.

## Control flow
Probe begins in `at_dma_probe()`. It derives capability masks from the matched SoC type, maps registers, acquires the clock and IRQ, forces the controller off, creates DMA pools for LLIs and memset helper words, clears pending interrupts, initializes every channel with `virt-dma`, installs the common dmaengine callbacks, conditionally exposes prep methods based on capability mask, enables the controller, registers the dmaengine device, and optionally registers an OF DMA controller.

Descriptor preparation is feature-specific but follows the same pattern: allocate `struct at_desc`, allocate one or more LLIs from the DMA pool, populate source/destination addresses plus control words, chain descriptors with `atdma_lli_chain()`, terminate the chain with `set_lli_eol()`, and return a `virt-dma` transaction. Slave and cyclic modes additionally derive widths, chunk sizes, and peripheral interface settings from `dma_slave_config` and device-tree-provided channel metadata.

Execution starts when `atc_issue_pending()` sees queued work on an idle channel. `atc_dostart()` removes the next virtual descriptor from the queue, points hardware at the first LLI, programs optional picture-in-picture stride registers, and enables the channel. Non-cyclic completions flow through `at_dma_interrupt()` to `atdma_handle_chan_done()`, which either emits a cyclic callback or completes the cookie and starts the next transaction if the channel is now idle.

Residue reporting is more complex than many DMA drivers. `atc_get_llis_residue()` uses repeated reads of `DSCR` and `CTRLA` to infer a stable current LLI without pausing the transfer, specifically to avoid RX overruns or TX underruns for FIFO-less peripherals. Suspend/resume logic preserves CFG/interrupt state globally and, for cyclic channels, also preserves the next descriptor address so cyclic streams can resume correctly.

## Dependencies
- Linux dmaengine core plus `virt-dma`.
- DMA pool API for hardware LLIs and a small memset source buffer pool.
- OF DMA support and AT91 DMA DT bindings for slave/peripheral channel translation.
- Clock framework, IRQ framework, and platform device infrastructure.

## Integration points
- Registers a `platform_driver` named `at_hdmac` with both OF and legacy platform-ID matching.
- Exposes capabilities based on SoC data: some variants are memcpy-only while richer variants also expose interleave, memset, slave, cyclic, and private DMA capabilities.
- Uses `at_dma_xlate()` to translate DT cells into controller-specific `at_dma_slave` config and to annotate the selected channel with memory/peripheral interface routing.
- Implements system sleep PM via `prepare`, `suspend_noirq`, and `resume_noirq`.

## Risks
- The driver has many mode-specific descriptor constructors; regressions in one path can hide behind others because the hardware supports a broad feature matrix.
- Residue calculation for linked descriptors is intentionally race-aware but still heuristic; if descriptor advancement outruns the retry loop, `atc_tx_status()` reports `DMA_ERROR`.
- Error handling logs bad descriptor contents but then pretends completion succeeded for upper layers, which can mask the original failure cause.
- Cyclic mode relies on users pausing channels before suspend; the driver warns and forces pause if they do not, but that can still interact poorly with real-time peripherals.
- `chan->private` ownership is shared with OF translation and must be cleaned carefully in `atc_free_chan_resources()` to avoid leaks or stale configuration.

## Test/build signals
- Build signals include `subsys_initcall(at_dma_init)`, `MODULE_ALIAS("platform:at_hdmac")`, and separate capability tables for SoC variants.
- Runtime success signals are creation of both DMA pools, successful `dma_async_device_register()`, optional OF DMA controller registration, and channel IRQ enablement during probe.
- Negative signals include probe failure on clock/IRQ/pool allocation, cyclic configuration rejection for invalid alignment or size, and explicit logs for bad submitted descriptors or OF DMA controller registration failure.
