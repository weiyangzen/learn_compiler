# Research: sources/linux/drivers/dma/fsldma.c

## Purpose
This file implements the Freescale Elo/EloPlus DMA engine driver for MPC83xx/MPC85xx style controllers. It exposes DMAEngine `DMA_MEMCPY` and `DMA_SLAVE` services, parses OpenFirmware children as per-channel devices, manages hardware link descriptors, services channel or controller interrupts, and handles suspend/resume for idle channels.

## Important APIs/data structures
- `struct fsldma_device`: top-level controller state, MMIO base, shared `dma_device`, per-channel pointers, feature flags, IRQ, and address width.
- `struct fsldma_chan`: per-channel runtime state including descriptor queues (`ld_pending`, `ld_running`, `ld_completed`), tasklet, MMIO register block, feature callbacks, and DMAEngine channel object.
- `struct fsl_desc_sw`: software wrapper around a hardware link descriptor plus async-tx metadata and linked-list nodes.
- Descriptor/register helpers: `set_sr/get_sr`, `set_mr/get_mr`, `set_cdar/get_cdar`, `set_bcr/get_bcr`, `set_desc_*`, `set_ld_eol`.
- DMAEngine entry points: `fsl_dma_alloc_chan_resources`, `fsl_dma_free_chan_resources`, `fsl_dma_prep_memcpy`, `fsl_dma_device_config`, `fsl_dma_memcpy_issue_pending`, `fsl_tx_status`, `fsl_dma_device_terminate_all`.
- Platform/OF entry points: `fsldma_of_probe`, `fsldma_of_remove`, `fsldma_suspend_late`, `fsldma_resume_early`, `fsldma_init`, `fsldma_exit`.
- Exported API: `fsl_dma_external_start()` toggles the external-start feature on a channel.

## Control flow
- Probe starts in `fsldma_of_probe()`: allocate `fsldma_device`, map controller registers, derive DMA address width from `of_match` data, configure the shared DMAEngine methods/capabilities, then walk child DT nodes and call `fsl_dma_chan_probe()` for each compatible channel node.
- `fsl_dma_chan_probe()` allocates a `fsldma_chan`, maps per-channel registers, derives channel id from the resource address, initializes descriptor queues and tasklet, assigns feature-specific callbacks, hooks the DMAEngine channel into `fdev->common.channels`, and records the channel IRQ.
- After channels exist, `fsldma_request_irqs()` prefers a controller IRQ via `fsldma_ctrl_irq()`; otherwise it binds per-channel IRQs directly to `fsldma_chan_irq()`.
- Submit path: `fsl_dma_prep_memcpy()` slices large copies into one or more `fsl_desc_sw` descriptors, links them in memory with `set_desc_next()`, marks the tail with `set_ld_eol()`, and returns the first async descriptor. `fsl_dma_tx_submit()` assigns cookies and splices the transaction into `ld_pending`. `fsl_dma_memcpy_issue_pending()` calls `fsl_chan_xfer_ld_queue()` to move pending work into `ld_running`, program `CDAR`, and start hardware.
- Completion path: IRQ handlers clear status bits and schedule `dma_do_tasklet()`. The tasklet marks the channel idle and calls `fsldma_cleanup_descriptors()`, which walks completed running descriptors, invokes callbacks/dependency chaining via `fsldma_run_tx_complete_actions()`, moves ack-waiting descriptors to `ld_completed`, frees acked descriptors, and starts the next queued transaction.
- Teardown/suspend: `fsl_dma_device_terminate_all()` halts hardware and frees all queues. `fsldma_of_remove()` unregisters the DMA device, frees IRQs/channels, unmaps MMIO, and releases the controller object. PM suspend refuses to proceed if any channel is busy; resume restores saved mode-register state with start/abort bits cleared.

## Dependencies
- Linux DMAEngine core and async-tx helpers from `<linux/dmaengine.h>` and local `"dmaengine.h"`.
- DMA memory pool API via `<linux/dmapool.h>` for 32-byte-aligned link descriptors.
- OF/platform infrastructure via `<linux/of*.h>` and `<linux/platform_device.h>`.
- Register and structure definitions from [fsldma.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/fsldma.h).
- Public Freescale DMA consumer header `<linux/fsldma.h>`.

## Integration points
- Consumed by device-tree matched platform devices with compatibles `fsl,elo3-dma`, `fsl,eloplus-dma`, or `fsl,elo-dma`, plus per-channel child compatibles `fsl,eloplus-dma-channel` and `fsl,elo-dma-channel`.
- Integrates with DMAEngine clients through `device_prep_dma_memcpy`, `device_config`, `device_issue_pending`, and `device_tx_status`.
- Shares structure/layout contracts and endianness helpers with [fsldma.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/fsldma.h).
- The exported `fsl_dma_external_start()` lets external users toggle hardware start-pin behavior without touching the rest of the driver.

## Risks
- Channel id derivation from MMIO resource offsets is implicit and can break if DT register layout changes.
- Descriptor cleanup depends on hardware `CDAR` state and idle detection; mismatches can strand descriptors in `ld_running`.
- `fsl_dma_device_config()` only supports external request-count programming when `set_request_count` is populated, so feature mismatches fail with `-ENXIO`.
- Suspend only supports fully idle channels; active work blocks system suspend with `-EBUSY`.
- The driver assumes consistent feature bits across all channels in one controller and only warns on mismatch.

## Test/build signals
- Build wiring is internal to this C file via `subsys_initcall(fsldma_init)` and `module_exit(fsldma_exit)`, with OF match table `fsldma_of_ids`.
- Successful probe logs per-channel discovery and registers a DMAEngine provider.
- Interrupt, tasklet, and PM code paths are all in this file, so basic validation signals are: successful DMA async registration, IRQ request success, descriptor pool creation, and clean suspend/resume on idle hardware.
