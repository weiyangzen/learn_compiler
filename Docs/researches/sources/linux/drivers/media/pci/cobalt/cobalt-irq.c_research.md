# Research: sources/linux/drivers/media/pci/cobalt/cobalt-irq.c

## Purpose
Handles Cobalt MSI interrupts, DMA buffer completion, ADV subdevice interrupt deferral, FIFO/lost-data accounting, and IRQ diagnostic logging.

## Important APIs/Data Structures
Exports `cobalt_irq_handler`, `cobalt_irq_work_handler`, and `cobalt_irq_log_status`. Internal `cobalt_dma_stream_queue_handler` removes completed buffers from `struct cobalt_stream::bufs`, validates video stability through FPGA register maps, and completes VB2 buffers.

## Control Flow
The hard IRQ handler reads DMA interrupt status and sysstat edge/mask bits, clears them, iterates streams, handles DMA completions, records ADV interrupt flags, detects full FIFO conditions, queues work, and updates counters. The work handler services deferred ADV interrupts by calling each subdevice's `interrupt_service_routine` and then re-enables that stream's ADV interrupt mask. DMA completion may enter a stabilization state where freewheel/CVI/video-measure/clock-loss registers are checked before buffers are marked good.

## Dependencies
Depends on Cobalt BAR helpers, stream metadata from `cobalt-driver.h`, VB2 buffer completion, ADV7604 interrupt behavior, Omnitek DMA status, and Cobalt register-map headers for video measure, CVI, freewheel, and clock-loss blocks.

## Integration Points
Registered by `cobalt_setup_pci` via `request_irq`; its work handler is initialized in `cobalt_probe`. It interacts with `cobalt-v4l2.c` queue state and `cobalt-omnitek.c` DMA descriptor execution.

## Risks
IRQ code assumes the first queued VB2 buffer corresponds to the completed descriptor. Empty buffer lists produce an error and no recovery beyond return. Video lock/freewheel state has multiple flags (`unstable_frame`, `enable_cvi`, `enable_freewheel`, `skip_first_frames`) that must stay consistent across interrupt boundaries. Mask/edge manipulation must avoid losing subdevice interrupts.

## Test/Build Signals
Runtime signals include incrementing DMA/ADV counters in log status, VB2 buffers completing with correct sequence/timestamps, FIFO warnings under stress, and stable recovery after clock loss or input timing changes.
