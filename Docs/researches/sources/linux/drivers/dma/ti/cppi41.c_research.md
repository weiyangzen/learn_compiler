# Research: sources/linux/drivers/dma/ti/cppi41.c

## Purpose
This file implements the TI CPPI 4.1 DMA engine used primarily by AM335x and DA8xx USB subsystems. It exposes DMAengine slave channels for RX/TX endpoints while directly managing queue manager descriptors, scheduler setup, teardown descriptors, and runtime PM.

## Important APIs/Data Structures
- `struct cppi41_channel`: one logical RX or TX DMA channel with an embedded DMAengine channel/descriptor, queue IDs, teardown state, and residue tracking.
- `struct cppi41_desc`: hardware packet descriptor layout (`pd0`..`pd7`) written to coherent memory.
- `struct chan_queues`: submit/completion queue pair for a logical endpoint.
- `struct cppi41_dd`: controller-level device holding DMAengine registration, queue manager scratch/descriptors, MMIO bases, queue topology, pending list, and PM state.
- Static queue tables such as `am335x_usb_queues_tx/rx` and `da8xx_usb_queues_tx/rx`.
- DMAengine hooks: `cppi41_dma_alloc_chan_resources`, `cppi41_dma_free_chan_resources`, `cppi41_dma_tx_status`, `cppi41_dma_issue_pending`, `cppi41_dma_prep_slave_sg`, `cppi41_stop_chan`.
- OF/provider hooks: `cppi41_dma_xlate`, `cpp41_dma_filter_fn`, `of_dma_controller_register`.

## Control Flow
- Probe selects platform-specific queue topology from the OF match table, maps controller/scheduler/queue-manager windows, enables runtime PM, reads channel count, initializes queue manager scratch and descriptor memory, creates RX/TX DMA channels, installs the shared IRQ, registers the DMAengine device, and exposes an OF DMA provider.
- Channel allocation initializes the embedded async descriptor and, for RX channels, programs the host packet completion queue register.
- `cppi41_dma_prep_slave_sg` fills one or more packet descriptors in coherent memory from SG entries, but currently still returns only one DMAengine descriptor per logical channel.
- `issue_pending` appends the channel to the controller pending list and either runs the queue immediately or leaves it queued until runtime resume.
- `cppi41_run_queue` serializes descriptor submission order by calling `push_desc_queue`, which programs GCR state, publishes the coherent descriptor, tracks the active channel in `chan_busy[]`, and writes the queue-manager enqueue register.
- IRQ handling scans queue-manager pending bits for completion queues, pops completed descriptors, maps them back to logical channels via descriptor physical address, computes residue from packet descriptor fields, completes the DMA cookie, and invokes the callback.
- Termination either removes a not-yet-submitted channel from the pending list or performs a hardware teardown sequence using a special teardown descriptor and repeated completion polling.
- Suspend/resume disable and reconstruct scheduler/queue-manager state; runtime suspend just marks the engine as suspended and requires the pending list to be empty.

## Dependencies
- DMAengine core plus the local `../dmaengine.h` helpers.
- DMA coherent memory for descriptor pools and queue-manager scratch RAM.
- OF resources for controller, scheduler, queue manager windows, IRQ, and channel count.
- Runtime PM with autosuspend to keep the controller awake across long USB transfers.

## Integration Points
- Consumed by DT clients through `cppi41_dma_xlate`; clients pass two OF arguments interpreted by `cpp41_dma_filter_fn` as USB port number and TX/RX direction.
- Platform data is encoded in the per-compatible queue tables, so endpoint numbering is tightly coupled to AM335x or DA8xx USB wiring.
- Completion callbacks are standard DMAengine async callbacks, allowing upper USB layers to be notified without direct CPPI knowledge.

## Risks
- SG support is partial: the prep path iterates multiple SG entries into consecutive descriptors but comments state multi-descriptor USB SG is not fully supported yet.
- The teardown path depends on delicate descriptor ordering and bounded retry loops; timeout or unexpected descriptor return order leaves warnings and could leak active state.
- Runtime PM correctness is critical because `chan_busy[]` holds implicit usage counts paired across submit/completion or stop.
- The driver assumes queue tables cover all possible requested ports; out-of-range port numbers fail only through filter warnings.

## Test/Build Signals
- Build-time signals: per-platform OF match table and `module_platform_driver`.
- Runtime success indicators: successful coherent allocation, queue-manager initialization, IRQ registration, and OF DMA controller registration.
- Runtime failure indicators: teardown retry warnings, `Failed to pm_runtime_get`, invalid `dma-channels` properties, and completion IRQs returning unknown descriptors.

