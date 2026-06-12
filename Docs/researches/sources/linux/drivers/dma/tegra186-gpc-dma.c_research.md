# Research: sources/linux/drivers/dma/tegra186-gpc-dma.c

## Purpose
This driver implements NVIDIA Tegra GPCDMA as a Linux DMAengine provider for slave SG transfers, cyclic transfers, memory copies, and memory set operations. It supports multiple Tegra generations through chip-specific behavior tables, manages per-channel stream IDs for IOMMU integration, and programs each DMA request as one or more precomputed register images stored in software descriptors.

## Important APIs and Data Structures
`struct tegra_dma` is the controller-wide state. It stores chip capabilities (`struct tegra_dma_chip_data`), reserved slave-ID bitmaps for mem-to-dev and dev-to-mem directions, the enabled channel mask, base MMIO pointer, reset handle, the registered `dma_device`, and a flexible array of `struct tegra_dma_channel`.

`struct tegra_dma_chip_data` captures SoC variation: number of channels, per-channel register span, maximum transfer count, whether hardware pause is supported, and which termination helper should be used (`tegra_dma_stop_client()`, `tegra_dma_pause()`, or `tegra_dma_pause_noerr()`).

`struct tegra_dma_channel` is the execution context for one hardware channel. It embeds `virt_dma_chan`, tracks the active descriptor, channel ID, IRQ, slave ID, saved stream ID, current status, transfer direction used for SID reservation, and the client-supplied `dma_slave_config`.

`struct tegra_dma_desc` is the virtual descriptor. It records total requested and transferred bytes, SG index/count, a cyclic flag, the owning channel pointer, and a flexible array of `struct tegra_dma_sg_req`.

`struct tegra_dma_sg_req` stores the length of one sub-transfer plus a fully prepared `struct tegra_dma_channel_regs` image (`csr`, `src_ptr`, `dst_ptr`, `high_addr_ptr`, `mc_seq`, `mmio_seq`, `wcount`, and `fixed_pattern`). This is the key abstraction: prep code computes register programming once, then runtime code mostly streams those cached values into hardware.

Important DMAengine hooks are `tegra_dma_slave_config()`, `tegra_dma_prep_slave_sg()`, `tegra_dma_prep_dma_cyclic()`, `tegra_dma_prep_dma_memcpy()`, `tegra_dma_prep_dma_memset()`, `tegra_dma_issue_pending()`, `tegra_dma_tx_status()`, `tegra_dma_terminate_all()`, `tegra_dma_device_pause()`, `tegra_dma_device_resume()`, and `tegra_dma_chan_synchronize()`.

## Control Flow
Probe in `tegra_dma_probe()` selects chip data from the compatible string, allocates the controller plus channel array, maps registers, resets the controller, fetches the device IOMMU stream ID, reads or defaults `dma-channel-mask`, initializes one `virt_dma_chan` per enabled hardware channel, programs the stream ID into each channel’s MCSEQ register, fills the DMAengine capability table, registers with DMAengine, and publishes OF DMA translation.

Configuration is split between a generic channel setup phase and per-request prep. `tegra_dma_slave_config()` caches the client `dma_slave_config` and marks the channel configured. Before preparing slave or cyclic work, `tegra_dma_sid_reserve()` enforces one user per slave ID and direction by setting bits in controller-wide reservation masks.

Preparation routines build software descriptors as arrays of register images:
- `tegra_dma_prep_dma_memcpy()` and `tegra_dma_prep_dma_memset()` each allocate a one-element descriptor, validate 4-byte alignment and size limits, and fill fixed memory-to-memory or fixed-pattern register sets.
- `tegra_dma_prep_slave_sg()` validates channel configuration, derives APB/MMIO settings with `get_transfer_param()`, computes burst encodings, then emits one `sg_req` per scatterlist entry.
- `tegra_dma_prep_dma_cyclic()` validates period layout, reserves the slave ID, and emits one `sg_req` per period with `cyclic = true`.

Execution starts in `tegra_dma_issue_pending()`. If no descriptor is active and the virtual queue has pending work, `tegra_dma_start()` dequeues the next `virt_dma_desc`, associates it with the channel, writes the first request’s register image into hardware, and enables the DMA channel. For cyclic work, `tegra_dma_issue_pending()` immediately calls `tegra_dma_configure_next_sg()` so the second transfer is preloaded as soon as the first becomes busy, matching hardware ping-pong expectations.

Interrupt handling in `tegra_dma_isr()` first checks and logs any channel error status, then processes end-of-chain completion when `STATUS_ISE_EOC` is set. For cyclic descriptors it invokes `vchan_cyclic_callback()` and preloads the next SG entry. For non-cyclic descriptors it increments `sg_idx`; once the last request is done, `tegra_dma_xfer_complete()` completes the cookie, frees the slave-ID reservation, clears `dma_desc`, and marks the channel complete. Otherwise it restarts the next SG request.

Termination is chip-specific but follows a common shell. `tegra_dma_terminate_all()` calls the chip’s `terminate()` hook on active work, terminates the virt-dma descriptor, disables the channel, clears status, frees any reserved slave ID, drains queued descriptors, and returns the channel to an idle state. PM resume resets the controller and reprograms each channel’s stream ID.

## Dependencies
The driver depends on Linux DMAengine with `virt-dma.h`, platform-driver services, reset control, OF DMA registration, IOMMU stream-ID helpers, and register polling. It also depends on `dt-bindings/memory/tegra186-mc.h` and `tegra_dev_iommu_get_stream_id()` to integrate DMA traffic with the Tegra memory controller and IOMMU domain.

Unlike linked-list DMA engines, this file keeps descriptor state entirely in software and streams one SG request at a time into hardware registers, so its main dependency is the accuracy of the cached register images rather than any DMA pool.

## Integration Points
Device tree integration uses the compatible table for Tegra186, Tegra194, and Tegra234 variants and an OF DMA translation function where the DMA specifier’s first argument becomes `tdc->slave_id`. Probe also consumes `dma-channel-mask`; missing values default to `TEGRA_GPCDMA_DEFAULT_CHANNEL_MASK`, which reserves channel 0.

Client drivers integrate through the standard DMAengine prep/config APIs. For slave and cyclic transfers, they must provide a valid `dma_slave_config` with supported 1-, 2-, or 4-byte peripheral widths and aligned buffer addresses and sizes.

IOMMU integration is first-class: each channel is programmed with the device stream ID during probe and again after PM resume. That means the controller is designed to operate in systems where DMA translation and stream isolation are mandatory.

## Risks
Alignment and size constraints are strict. Memcpy, memset, slave SG, and cyclic paths reject unaligned addresses, lengths not divisible by four, or transfers above `max_dma_count`, so client misuse fails hard at prep time.

Slave-ID reservation is global state. If a prep path reserves a SID and later exits through an error path without freeing it, future users of that peripheral direction can be blocked. The code is careful in the common paths, but this remains an important maintenance hazard.

Residue reporting is burst-granularity and derived from word counts. `tegra_dma_get_residual()` mixes completed-byte accounting with the live `XFER_COUNT` register and special-cases `ISE_EOC`, so exactness depends on interrupt timing, especially for cyclic transfers.

Termination behavior varies by SoC. Tegra186 stops clients by rewriting `REQ_SEL`, Tegra194 pauses directly, and Tegra234 ignores pause errors. That variation is correctly abstracted in `chip_data`, but it means regressions can be generation-specific and not obvious from shared code paths.

## Test and Build Signals
Build success requires Tegra platform support, DMAengine/virt-dma, OF DMA, reset control, IOMMU stream-ID plumbing, and the GPCDMA-compatible platform device. The driver registers as a normal platform driver with PM hooks.

Code-level signals for runtime validation include:
- successful `tegra_dev_iommu_get_stream_id()` and per-channel `tegra_dma_program_sid()` during probe
- successful `dma_async_device_register()` and `of_dma_controller_register()`
- pause support behaving according to the selected chip data
- `tegra_dma_isr()` clearing `STATUS_ISE_EOC` and advancing SG requests without leaving stale active descriptors
- PM suspend refusing with `-EBUSY` if any enabled channel still owns `dma_desc`

The built-in debug path is strong: channel register dumps are emitted on pause timeouts, burst-completion timeouts, and hardware error interrupts, which makes this file comparatively observable during bring-up and fault analysis.
