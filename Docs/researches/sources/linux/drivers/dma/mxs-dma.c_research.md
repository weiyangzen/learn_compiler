# Research: sources/linux/drivers/dma/mxs-dma.c

## Purpose
This file implements the Freescale/NXP MXS APBH/APBX DMA engine driver. It serves slave and cyclic DMA clients by constructing command chain words (CCWs) in coherent memory and driving per-channel execution through controller registers and per-channel interrupts.

## Important APIs and Data Structures
- `struct mxs_dma_ccw`: hardware command descriptor containing next pointer, transfer mode bits, byte count, buffer address, and optional PIO words.
- `struct mxs_dma_chan`: per-channel state with embedded `dma_chan`, one reusable `dma_async_tx_descriptor`, coherent CCW block, tasklet, IRQ number, status, and flags such as `MXS_DMA_SG_LOOP` and `MXS_DMA_USE_SEMAPHORE`.
- `struct mxs_dma_engine`: controller-wide state containing variant ID/type, MMIO base, clock, registered `dma_device`, channel array, platform device pointer, and channel count.
- `mxs_dma_prep_slave_sg()`: populates CCWs for scatter-gather slave or PIO operations.
- `mxs_dma_prep_dma_cyclic()`: creates a cyclic ring of CCWs with semaphore-assisted looping.
- `mxs_dma_enable_chan()`, `mxs_dma_reset_chan()`, `mxs_dma_pause_chan()`, `mxs_dma_resume_chan()`: direct channel control helpers.
- `mxs_dma_int_handler()`: per-channel IRQ handler that interprets completion and error state, optionally resets the channel, updates DMA status, completes cookies, and schedules the callback tasklet.
- `mxs_dma_probe()`: builds the `dma_device`, initializes channels, performs controller reset/enable, registers the async device, and registers an OF DMA translator.

## Control Flow
- Probe reads `dma-channels` from DT, determines controller type from the match data, maps MMIO space, acquires the clock, initializes all 16 logical channels, performs controller reset and burst/IRQ setup, and registers the DMA engine.
- Channel resource allocation allocates one coherent CCW block per client channel, requests that channel’s IRQ, enables the controller clock, resets the channel, and initializes the single reusable async descriptor.
- `device_prep_slave_sg` builds a CCW chain in the preallocated block. If a chain is already in progress, it appends by patching the previous terminal CCW back into a chain entry. PIO mode is encoded when `direction == DMA_TRANS_NONE`.
- `device_prep_dma_cyclic` builds a closed ring of CCWs and sets loop/semaphore flags so the interrupt handler can replenish the semaphore count.
- `tx_submit` only assigns a cookie because descriptors are prebuilt in-place in channel memory.
- `device_issue_pending` is wired directly to `mxs_dma_enable_chan()`, which programs the channel’s next-command address and starts execution by writing the semaphore register.
- The IRQ handler identifies the channel from the IRQ number, checks completion and error registers, clears interrupt bits, resets on real error, maintains cyclic state when looping, completes cookies for terminal work, and schedules the per-channel tasklet to invoke callbacks.
- Resource free disables the channel, frees the IRQ, frees coherent CCW memory, and disables the clock.

## Dependencies
- Linux DMAEngine core, platform bus, OF DMA helpers, clock framework, coherent DMA mapping, tasklets, and STMP reset/register offset helpers.
- Device-tree compatible strings for the four supported APBH/APBX variants.
- Per-channel IRQ resources sourced from the platform device.

## Integration Points
- Registers a `dma_device` supporting `DMA_SLAVE` and `DMA_CYCLIC`.
- Uses `devm_of_dma_controller_register()` with `mxs_dma_xlate()` so DT clients select channels by one-cell specifier.
- Exposes bus width and direction constraints through `src_addr_widths`, `dst_addr_widths`, `directions`, and `residue_granularity`.
- Depends on `platform_get_irq()` both in channel filter selection and runtime IRQ mapping.
- Uses the clock both for early controller init and per-channel allocation/free.

## Risks
- One reusable async descriptor per channel means overlapping client preparations on the same channel are tightly constrained by driver sequencing rather than independent descriptor objects.
- Append semantics in `mxs_dma_prep_slave_sg()` rely on callers using the documented flag pattern correctly; misuse can corrupt the chain layout.
- Error handling distinguishes completion+termination from true error with bit arithmetic; variant-specific status behavior could be fragile.
- Reset paths include hardware workarounds for APBX `READ_FLUSH`; the comment indicates real hardware stall hazards.
- The cyclic path depends on semaphore replenishment in the IRQ handler; missing interrupts would stall the loop.

## Test/Build Signals
- Successful probe logs `initialized`.
- `builtin_platform_driver(mxs_dma_driver)` shows this driver is intended to be built into the kernel rather than as a loadable module in this tree configuration.
- Probe validates DT property `dma-channels` and registers the OF DMA controller, which are useful boot-time signals.
- `dma_set_max_seg_size(dev, MAX_XFER_BYTES)` encodes a concrete scatter-gather limit that tests should respect.
