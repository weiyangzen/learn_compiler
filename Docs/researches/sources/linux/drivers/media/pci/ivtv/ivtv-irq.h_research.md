# Research: sources/linux/drivers/media/pci/ivtv/ivtv-irq.h

## Purpose
Defines ivtv interrupt bit masks and declares the IRQ/DMA helper entry points shared with driver setup, stream code, and timer setup.

## Important APIs/Data Structures
Important constants include encoder capture, EOS, VBI, DMA complete, PIO complete, decoder data request, decoder vsync, DMA error, and mask groups such as `IVTV_IRQ_MASK_INIT`, `IVTV_IRQ_MASK_CAPTURE`, and `IVTV_IRQ_MASK_DECODE`. It declares `ivtv_irq_handler`, `ivtv_irq_work_handler`, `ivtv_dma_stream_dec_prepare`, and `ivtv_unfinished_dma`.

## Control Flow
No direct flow is implemented. The masks control which interrupt bits are enabled or disabled by other modules, and the prototypes provide the interrupt and timer callbacks.

## Dependencies
Requires kernel `BIT()` definitions, `irqreturn_t`, `struct kthread_work`, `struct timer_list`, and ivtv stream types through surrounding includes.

## Integration Points
`ivtv-streams.c` uses mask constants while starting and stopping capture/decode. The core driver registers `ivtv_irq_handler` as the PCI interrupt handler and initializes the work/timer callbacks declared here.

## Risks
Changing bit definitions or grouped masks alters hardware interrupt semantics globally. Masking the wrong bit can stall DMA, suppress EOS, or flood vsync handling.

## Test/Build Signals
Build catches missing type dependencies. Runtime checks should confirm expected IRQ mask values during capture and decode startup, plus working DMA timeout handling through `ivtv_unfinished_dma`.
