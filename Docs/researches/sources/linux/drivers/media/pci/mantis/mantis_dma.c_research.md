# Research: sources/linux/drivers/media/pci/mantis/mantis_dma.c

## Purpose
`mantis_dma.c` manages the Mantis bridge DMA buffer, RISC command program, DMA start/stop, and DVB demux handoff of completed transport-stream blocks.

## Important APIs/Data Structures
Exported functions are `mantis_dma_init`, `mantis_dma_exit`, `mantis_dma_start`, `mantis_dma_stop`, and `mantis_dma_xfer`. The code uses `mantis->buf_cpu/buf_dma` for a 64 KiB coherent TS buffer and `mantis->risc_cpu/risc_dma` for a page-sized RISC program. RISC opcodes include `RISC_WRITE`, `RISC_JUMP`, `RISC_IRQ`, and `RISC_STATUS`.

## Control Flow
Init allocates coherent DMA and RISC buffers. `mantis_dma_start` emits a circular RISC program, writes the RISC start address, enables GPIF read/write mode, unmasks RISC interrupts, and starts FIFO/DCAP/RISC. IRQ handling updates `busy_block` and queues `bh_work`; `mantis_dma_xfer` walks from `last_block` to `busy_block` and feeds each block to `dvb_dmx_swfilter` or `dvb_dmx_swfilter_204`. Stop disables engine bits and masks RISC interrupts.

## Dependencies
It depends on PCI coherent DMA APIs, Mantis register definitions, common state, and DVB demux software filters.

## Integration Points
DVB feed start/stop in `mantis_dvb.c` controls DMA lifetime; IRQ dispatch in `mantis_cards.c` drives bottom-half processing.

## Risks
Buffer/block macros are tightly coupled; changing sizes can overflow the RISC page or desynchronize interrupt status. `busy_block` and `last_block` are shared between IRQ and work context and require careful ordering.

## Test/Build Signals
Build verifies DMA APIs and DVB symbols. Runtime signals are stable TS delivery, no DMA allocation failures, no RISC interrupt storms, and clean stop when feeds drop to zero.
