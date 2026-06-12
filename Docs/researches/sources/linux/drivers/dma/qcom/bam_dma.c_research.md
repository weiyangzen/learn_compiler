# Research: sources/linux/drivers/dma/qcom/bam_dma.c

## Purpose
`bam_dma.c` implements Qualcomm's BAM DMA controller as a dmaengine slave-DMA provider. It manages per-pipe descriptor FIFOs in external memory, programs channel direction/configuration, services IRQs, integrates with OF DMA lookup, and supports runtime PM for locally or remotely controlled BAM instances.

## Important APIs and Data Structures
- `struct bam_desc_hw`: packed BAM FIFO descriptor with buffer address, size, and flag bits.
- `struct bam_async_desc`: software transfer object built on `virt_dma_desc`, holding the remaining descriptor count, currently active descriptor pointer, aggregate transfer length, per-transaction flags, direction, and flexible descriptor array.
- `struct reg_offset_data` and the `bam_v1_3_reg_info` / `bam_v1_4_reg_info` / `bam_v1_7_reg_info` tables: abstract hardware register layout differences across BAM revisions.
- `struct bam_chan`: per-pipe dmaengine channel containing the FIFO memory, head/tail indices, runtime slave configuration, pause/reconfigure state, and list of descriptors currently committed to hardware.
- `struct bam_device`: controller-wide state including registers, channel array, execution environment (`ee`), remote-control/power flags, clock, IRQ, active-channel count, and a tasklet used to launch queued work.
- Core hooks include `bam_alloc_chan()`, `bam_free_chan()`, `bam_slave_config()`, `bam_prep_slave_sg()`, `bam_issue_pending()`, `bam_tx_status()`, `bam_pause()`, `bam_resume()`, and `bam_dma_terminate_all()`.

## Control Flow
- Probe in `bam_dma_probe()` allocates controller state, selects the correct register-layout table from the OF compatible string, maps registers, reads DT properties (`qcom,ee`, remote-control flags, and possibly `num-channels`/`qcom,num-ees` when no clock is available), enables the clock, initializes BAM-wide state with `bam_init()`, allocates channel objects, requests the IRQ, registers dmaengine and OF DMA interfaces, and enables runtime PM.
- Channel-resource allocation in `bam_alloc_chan()` lazily allocates a 32 KiB write-combined descriptor FIFO for the pipe. When the first active channel is opened on remotely powered hardware, it resets the BAM block.
- `bam_prep_slave_sg()` flattens an SG list into a flexible `bam_async_desc`, splitting segments larger than the FIFO limit and recording per-transaction flags like EOT, NWD, and CMD.
- `bam_issue_pending()` starts transfers immediately if the pipe has room; otherwise completion IRQs schedule `dma_tasklet()`, which scans channels and calls `bam_start_dma()` on any issued queue with space.
- `bam_start_dma()` initializes the pipe on first use, applies any new slave configuration, copies as many pending hardware descriptors as will fit into the circular FIFO, marks the last descriptor for interrupt generation when needed, advances tail pointers, and kicks hardware by writing `BAM_P_EVNT_REG`.
- `bam_dma_irq()` first calls `process_channel_irqs()` to clear per-pipe IRQs, advance FIFO head pointers using `BAM_P_SW_OFSTS`, complete fully consumed async descriptors, and requeue partially consumed ones. It then schedules the tasklet for additional work and clears global BAM error/empty/timer status if present.
- Termination and removal reset or reinitialize pipes before freeing queued descriptors, because hardware may still hold references to committed FIFO entries.

## Dependencies
- Linux dmaengine virtual-channel infrastructure via `../virt-dma.h` and `../dmaengine.h`.
- Device-tree DMA controller registration via `of_dma_controller_register()` and OF match data for versioned BAM layouts.
- Runtime PM and clocks via `pm_runtime_*()` and `clk_prepare_enable()` / `clk_disable_unprepare()`.
- DMA memory allocation via `dma_alloc_wc()` for descriptor FIFOs.
- Scatter-gather helpers and circular-buffer macros (`sg_nents_for_dma()`, `for_each_sg()`, `CIRC_SPACE`, `CIRC_CNT`).

## Integration Points
- OF compatibles `"qcom,bam-v1.3.0"`, `"qcom,bam-v1.4.0"`, and `"qcom,bam-v1.7.0"` choose the register layout at probe time.
- The driver registers as `"bam-dma-engine"` and exposes OF DMA translation through `bam_dma_xlate()`, mapping one DT argument to one BAM pipe.
- `dma_slave_config` changes are applied lazily through `bam_slave_config()` and `bam_apply_new_config()`, which means client configuration affects later FIFO kickoffs rather than immediate hardware writes.
- Runtime PM is marked IRQ-safe and autosuspend-enabled, so IRQ handlers and data-path functions actively bracket hardware register access with PM usage counts.

## Risks
- The descriptor FIFO is a circular buffer shared between software and hardware; head/tail accounting, wrap handling, and partial-consumption logic are subtle and central to correctness.
- `bam_dma_terminate_all()` warns that resetting a pipe while attached hardware is still active can cause fatal BAM errors or memory corruption; the client must quiesce the peripheral first.
- Layout indirection across BAM revisions reduces duplication but increases the chance of mismatched register offsets if DT compatibility or tables are wrong.
- The driver uses write-combined FIFO memory and relies on explicit barriers before enabling hardware or updating event registers; missing or reordered barriers would be hard to diagnose.
- PM failures in fast paths can quietly skip work start or cleanup progression because several functions return early on negative `pm_runtime_get_sync()` results.

## Test and Build Signals
- Built through `module_platform_driver(bam_dma_driver)` when `CONFIG_QCOM_BAM_DMA` is enabled.
- Probe-time validation includes required DT property checks for `qcom,ee` and, in clockless/remote cases, `num-channels` and `qcom,num-ees`.
- Runtime signals include successful OF DMA controller registration, IRQ-driven completion through `process_channel_irqs()`, and PM suspend/resume hooks in `bam_dma_pm_ops`.
- No dedicated self-test or KUnit coverage appears in the file; verification is primarily integration-level on supported Qualcomm platforms.
