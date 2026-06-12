# Research: sources/linux/arch/powerpc/include/asm/dma.h

## Purpose
Carries legacy ISA-style DMA controller definitions and helper routines needed to satisfy generic DMA support on PowerPC, especially old CHRP and similar systems.

## Important APIs/data structures
The file defines controller register addresses, page/count/address registers, `DMA_MODE_READ/WRITE`, `DMA_AUTOINIT`, the global `dma_spin_lock`, and inline helpers such as `claim_dma_lock()`, `release_dma_lock()`, `enable_dma()`, `disable_dma()`, `clear_dma_ff()`, and the rest of the classic DMA programming helpers in the file.

## Control flow
Callers serialize access with `dma_spin_lock`, then program the correct 8237 controller registers based on channel number. Inline helpers split channel handling between controller 1 (channels 0-3) and controller 2 (4-7), with channel 4 treated specially as cascade.

## Dependencies
Depends on `asm/io.h` and `linux/spinlock.h`, plus architecture-specific mode constants on PPC32.

## Integration points
Used by generic DMA code and by any legacy PowerPC platform still exposing ISA DMA semantics.

## Risks
The file itself notes that most of this barely applies to modern Power Macs. The helpers assume legacy 8237 behavior, physical addressing rules, and interrupt-disabled flip-flop discipline, so misuse on nonmatching hardware would be unsafe.

## Test/build signals
Build signals are successful generic DMA compilation. Runtime confidence mainly matters on older systems where ISA DMA still exists and can be exercised by legacy devices.
