# Research: sources/linux/arch/arm/mach-rpc/dma.c

## Purpose
Implements Acorn RiscPC DMA support, including IOMD hardware DMA channels, a floppy FIQ-backed pseudo-DMA path, and a virtual sound DMA stub.

## Important APIs/Data Structures
- `struct iomd_dma` extends the generic `dma_struct` with controller base, IRQ, current scatterlist position, and in-flight state.
- `iomd_get_next_sg()`, `iomd_dma_handle()`, `iomd_enable_dma()`, and `iomd_disable_dma()` implement scatter-gather progress and interrupt-driven refill for IOMD channels.
- `floppy_enable_dma()`, `floppy_disable_dma()`, and `floppy_get_residue()` implement the FIQ-based floppy path using handlers from `floppydma.S`.
- `rpc_dma_init()` registers the IOMD, floppy, and virtual sound channels with the ISA DMA API.

## Control Flow
At boot `rpc_dma_init()` resets the IOMD DMA engines, assigns base addresses and IRQs, then registers six hardware channels plus two virtual ones. On use, `iomd_enable_dma()` maps or adopts the current buffer/scatterlist, primes the controller, and enables the channel IRQ. The IRQ handler toggles between the A/B hardware buffers, refilling the next descriptor until an end-of-scatter/end-of-list condition is reached. Floppy DMA bypasses this with a claimed FIQ handler that moves bytes directly through register state.

## Dependencies
Depends on ISA DMA abstractions, IOMD MMIO registers, FIQ infrastructure, scatterlists, DMA mapping, and Acorn hardware address headers.

## Integration Points
This file is the machine backend for ISA-style DMA clients and floppy drivers on RiscPC. It also relies on assembly helpers from `floppydma.S`.

## Risks
The code mixes interrupt-driven double-buffer DMA, FIQ routines, and implicit cache-coherency shims for ISA-style callers. Errors in residue accounting, scatterlist advancement, or FIQ setup can cause silent data corruption.

## Test/Build Signals
Registered via `core_initcall(rpc_dma_init)`. Runtime signals are successful channel registration, working floppy transfers, and DMA devices progressing without stuck interrupts or buffer overruns.
