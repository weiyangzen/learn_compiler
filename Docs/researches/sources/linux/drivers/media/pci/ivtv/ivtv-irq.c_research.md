# Research: sources/linux/drivers/media/pci/ivtv/ivtv-irq.c

## Purpose
Handles ivtv hardware interrupts, DMA/PIO transfer scheduling, deferred IRQ work, VBI/YUV/PCM follow-up work, and DMA timeout recovery.

## Important APIs/Data Structures
Public entry points are `ivtv_irq_handler`, `ivtv_irq_work_handler`, `ivtv_dma_stream_dec_prepare`, and `ivtv_unfinished_dma`. Core state flows through `struct ivtv`, `struct ivtv_stream`, `struct ivtv_buffer`, stream queues, SG arrays, IRQ flags, DMA registers, and mailbox data returned by firmware.

## Control Flow
`ivtv_irq_handler` reads `IVTV_REG_IRQSTATUS`, masks and acknowledges bits, then dispatches DMA complete, DMA read, PIO complete, DMA error, encoder capture, VBI, decoder data request, EOS, audio mode, and vsync events. Encoder interrupts append firmware-reported regions to pending SG lists; later round-robin scheduling starts DMA or PIO. Decoder data requests pull full buffers into `q_predma` and prepare decoder DMA. Deferred work runs outside the hard IRQ path for PIO copies, VBI output, YUV register updates, and PCM ALSA callbacks.

## Dependencies
Depends on ivtv queue, UDMA, mailbox, VBI, YUV, V4L2 events, register access macros, timers, wait queues, and kthread work.

## Integration Points
Called by PCI IRQ registration in the driver core. It feeds capture/read queues used by fileops, notifies streams via wait queues, invokes `ivtv_process_vbi_data`, schedules YUV frame completion, and cooperates with `ivtv-udma.c` for user DMA.

## Risks
This is highly race-sensitive: DMA register state, mailbox flags, pending stream bits, and timer recovery must stay consistent. Bad SG sizing can corrupt buffers. Vsync handling intentionally handles missed self-clearing interrupts, so changes can affect event timing and YUV display stability.

## Test/Build Signals
Compile with IRQ, timer, and workqueue APIs. Runtime signals include stable capture under buffer pressure, no DMA timeout spam, VBI/MPEG combined DMA behaving correctly, decoder data requests waking writers, and V4L2 vsync/EOS events arriving.
