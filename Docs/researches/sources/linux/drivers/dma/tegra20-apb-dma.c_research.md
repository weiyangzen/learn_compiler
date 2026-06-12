# Research: sources/linux/drivers/dma/tegra20-apb-dma.c

## Purpose
This file implements the NVIDIA Tegra APB DMA controller as a Linux DMAengine provider for slave and cyclic transfers. It translates `dma_slave_config`, scatterlists, and cyclic audio-style buffers into controller register programming for Tegra20/Tegra30/Tegra114/Tegra148 variants.

## Important APIs/Data Structures
- `struct tegra_dma_chip_data`: per-SoC capabilities such as channel count, register stride, pause support, and separate word-count register support.
- `struct tegra_dma_channel_regs`: cached hardware register image for one transfer fragment.
- `struct tegra_dma_sg_req`: one programmed transfer fragment linked to a higher-level descriptor.
- `struct tegra_dma_desc`: software DMA descriptor tracking cookie, requested/transferred bytes, callback state, and SG fragment list.
- `struct tegra_dma_channel`: per-channel runtime state, free/pending lists, lock, tasklet, slave config, and ISR mode.
- DMAengine hooks: `tegra_dma_slave_config`, `tegra_dma_prep_slave_sg`, `tegra_dma_prep_dma_cyclic`, `tegra_dma_issue_pending`, `tegra_dma_tx_status`, `tegra_dma_terminate_all`, `tegra_dma_synchronize`.
- OF/provider hooks: `tegra_dma_of_xlate`, `of_dma_controller_register`.

## Control Flow
- Probe allocates one controller object sized for the matched SoC, maps registers, prepares clock/reset, initializes hardware, creates one IRQ-backed channel per hardware channel, and registers the DMAengine device and OF DMA provider.
- Transfer preparation splits SG or cyclic buffers into `tegra_dma_sg_req` nodes, fills per-fragment register images, chains them under one `tegra_dma_desc`, and assigns an ISR handler matching one-shot or cyclic mode.
- `tx_submit` splices prepared requests into the channel pending list and assigns the DMA cookie.
- `issue_pending` runtime-resumes the device, starts the head request, and preloads the next fragment for cyclic mode.
- ISR acknowledges end-of-chain status, dispatches the mode-specific handler, schedules the tasklet for callbacks, and wakes synchronization waiters.
- Completion paths either retire one-shot SG fragments and descriptors or rotate cyclic fragments while maintaining modulo byte accounting.
- Termination pauses hardware, optionally accounts partial progress from status/word-count registers, stops the engine, aborts queued fragments, clears callback backlog, and drops runtime PM usage.
- Suspend/resume rejects system suspend if any channel is busy and reinitializes controller registers on resume.

## Dependencies
- Linux DMAengine core (`dmaengine.h` and async cookie helpers).
- Platform resources: MMIO, per-channel IRQs, clock, reset control, runtime PM.
- Device tree match data via `of_device_get_match_data`.
- Tasklets, wait queues, and tracepoints (`trace/events/tegra_apb_dma.h`).

## Integration Points
- Exposes DMAengine capabilities `DMA_SLAVE`, `DMA_PRIVATE`, and `DMA_CYCLIC`.
- Consumed by DT clients through `of_dma_controller_register`; `dma_spec->args[0]` is treated as the APB slave request ID.
- Integrates with runtime PM so transfers power up the controller on demand.
- Variant data changes pause semantics and residue accounting behavior, especially on Tegra148 with separate word-count registers.

## Risks
- The driver only accepts interrupt-backed descriptors; non-`DMA_PREP_INTERRUPT` requests are rejected with a warning path.
- SG fragments must be 4-byte aligned and limited by `max_dma_count`; invalid client parameters fail late at prep time.
- Mixed cyclic and non-cyclic use on the same channel is rejected and depends on `isr_handler` state staying coherent.
- Residue accounting is subtle in cyclic mode because hardware counters can wrap before EOC; the code uses heuristics and warns on impossible backward movement.
- Older SoCs without per-channel pause rely on global pause/reference counting, which couples channel behavior and increases sensitivity to imbalance bugs.

## Test/Build Signals
- Build-time signals: `module_platform_driver`, OF match table, and chip-data tables for four Tegra generations.
- Runtime success indicators: probe log announcing registered channel count, successful `dma_async_device_register`, and OF controller registration.
- Runtime failure indicators: messages for invalid slave IDs, configuration while busy, failed clock/reset/PM enable, and DMA underflow aborts.

