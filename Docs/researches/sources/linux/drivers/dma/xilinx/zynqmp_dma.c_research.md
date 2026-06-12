# Research: sources/linux/drivers/dma/xilinx/zynqmp_dma.c

## Purpose
- Implements the Xilinx ZynqMP/Versal Gen 2 DMA engine driver for memory-copy workloads using hardware linked-list descriptors.
- Exposes the hardware as a DMAEngine provider with runtime PM, per-channel interrupt handling, descriptor pooling, and OF DMA registration.

## Important APIs/Data Structures
- `struct zynqmp_dma_device` owns the DMAEngine device, the single channel instance, and the main/APB clocks.
- `struct zynqmp_dma_chan` is the runtime channel object with free/pending/active/done lists, a software descriptor pool, coherent hardware descriptor memory, IRQ/tasklet state, bus-width and burst parameters, PM-related device pointer, and error/idle flags.
- `struct zynqmp_dma_desc_sw` represents one DMAEngine transaction. It stores memcpy endpoints and length plus pointers to the source and destination hardware linked-list descriptors.
- `struct zynqmp_dma_desc_ll` is the hardware descriptor format consumed by the DMA controller.
- Core entry points are `zynqmp_dma_alloc_chan_resources()`, `zynqmp_dma_prep_memcpy()`, `zynqmp_dma_tx_submit()`, `zynqmp_dma_issue_pending()`, `zynqmp_dma_device_terminate_all()`, `zynqmp_dma_synchronize()`, and `zynqmp_dma_device_config()`.
- Key helpers include `zynqmp_dma_config_sg_ll_desc()`, `zynqmp_dma_desc_config_eod()`, `zynqmp_dma_start_transfer()`, `zynqmp_dma_irq_handler()`, `zynqmp_dma_do_tasklet()`, and `zynqmp_dma_reset()`.

## Control Flow
- Probe begins in `zynqmp_dma_probe()`: allocate the device container, set a 44-bit DMA mask, advertise `DMA_MEMCPY`, bind DMAEngine callbacks, fetch clocks, enable runtime PM, wake the device, probe the channel, register the DMAEngine device, then register the OF DMA controller.
- `zynqmp_dma_chan_probe()` maps channel registers, reads mandatory DT properties like `xlnx,bus-width`, captures optional match-data quirks such as the alternate IRQ register offset, initializes the channel lists and tasklet, requests the channel IRQ, and runs `zynqmp_dma_init()` to clear status and configure coherency-related attributes.
- Channel resource allocation in `zynqmp_dma_alloc_chan_resources()` resumes the device through runtime PM, allocates an array of 32 software descriptors, allocates a contiguous coherent block that contains paired source and destination hardware descriptors for each slot, and links those buffers into the software pool.
- Memcpy preparation in `zynqmp_dma_prep_memcpy()` splits large copies at `ZYNQMP_DMA_MAX_TRANS_LEN`, consumes descriptors from the free pool, programs source/destination linked-list entries with `zynqmp_dma_config_sg_ll_desc()`, chains child descriptors through `tx_list`, marks the final descriptor pair with `zynqmp_dma_desc_config_eod()`, and returns the first descriptor’s async transaction.
- Submission via `zynqmp_dma_tx_submit()` assigns a cookie, patches the previous pending descriptor’s `nxtdscraddr` fields to point at the new transaction when needed, and appends the new descriptor to `pending_list`.
- `zynqmp_dma_issue_pending()` calls `zynqmp_dma_start_transfer()` under lock. If the channel is idle, that function programs burst settings, moves pending descriptors to `active_list`, writes the first source and destination descriptor addresses to the controller, enables interrupts, clears total-byte accounting, and starts the hardware.
- `zynqmp_dma_irq_handler()` acknowledges interrupt status, marks the channel idle on DONE, flags errors, handles overflow/accounting interrupts, and schedules the tasklet for completion or reset work.
- `zynqmp_dma_do_tasklet()` either resets the channel on error or uses the destination-account register to complete that many active descriptors, invokes callbacks and frees descriptors in `zynqmp_dma_chan_desc_cleanup()`, and restarts the next transfer if the engine is idle.
- Termination/freeing paths clear interrupt enables, free descriptor lists, kill the tasklet for synchronization, release coherent pools, and drop the runtime PM usage count.

## Dependencies
- Depends on DMAEngine core APIs and the internal DMAEngine helper header.
- Uses coherent DMA memory allocation, runtime PM, platform clocks, OF DMA controller registration, and 64-bit split-write helpers.
- Requires DT properties such as `xlnx,bus-width`; optionally consumes `dma-coherent` and match-data for alternate IRQ register offsets on Versal Gen 2.

## Integration Points
- Exposes a DMAEngine provider with `DMA_MEMCPY` capability and a trivial OF translator `of_zynqmp_dma_xlate()` that always returns the single slave channel.
- Integrates with runtime PM so channel resource allocation is also a power-on path, and teardown relies on autosuspend to power the device down.
- Uses DMA coherency state to program both data and descriptor attributes, so platform coherency wiring directly affects descriptor format and cache policy.

## Risks
- Descriptor accounting is pool-based and manual; `desc_free_cnt`, `free_list`, `pending_list`, `active_list`, and `tx_list` must stay consistent across normal completion, error reset, and terminate paths.
- The tasklet completes descriptors based on the destination-account register value, so hardware/accounting mismatches could under-complete or over-complete transactions.
- Large memcpy requests are internally fragmented; bugs in next-descriptor chaining or STOP-bit placement would surface only on multi-descriptor transfers.
- Error handling resets the channel and frees all descriptors, which is simple but can be disruptive if clients assume finer-grained recovery.
- Probe and runtime PM failures can leak partially initialized state if future edits miss the existing unwind pattern.

## Test/Build Signals
- Build signals: successful compilation against DMAEngine, runtime PM, and clock APIs.
- Runtime signals include probe errors for missing `xlnx,bus-width`, DMA mask failures, PM wakeup issues, and IRQ-time error or overflow diagnostics.
- Good regression tests include short and multi-descriptor memcpy runs, coherent versus non-coherent platforms, suspend/resume and autosuspend cycles, terminate-all during active traffic, and Versal Gen 2 compatibles that use the alternate IRQ offset.
