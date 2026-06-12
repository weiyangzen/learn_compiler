# Research: sources/linux/drivers/gpib/eastwood/fluke_gpib.c

## Purpose
This file implements the Fluke CDA/Eastwood GPIB driver for a customized CB7210/NEC7210-compatible controller connected to platform MMIO resources and a PL330 DMA channel. It offers unaccelerated, hybrid, and DMA-accelerated GPIB interfaces.

## Important APIs/Data Structures
The three registered `gpib_interface` objects are `fluke_unaccel`, `fluke_hybrid`, and `fluke`. They share wrappers around NEC7210 operations and differ mainly in read/write callback selection. `struct fluke_priv` carries the embedded `nec7210_priv`, MMIO resources, IRQ, DMA channel, DMA buffer, DMA port resource, and write-transfer counter mapping. The file also uses helper functions from `fluke_gpib.h` for paged CB7210 register access and bus status bits.

## Control Flow
Module init registers a platform driver, then registers all three GPIB interfaces. The platform probe records the platform device globally for later attach. Attach allocates private data, configures CB7210 register access, requests and maps MMIO resources for GPIB registers, DMA port, and write counter, requests the platform IRQ, tries to allocate DMA channel 0, then initializes the chip with reset, speed/clock setup, handshake mode, board online, pseudo IRQ polling, and IFC interrupt enable.

Normal wrappers delegate directly to NEC7210. Accelerated writes wait for source-handshake readiness, DMA chunks into the board, and handle final EOI by sending `AUX_SEOI` just before the last byte. Accelerated reads wait for listener/read-ready state, release RFD holdoff, DMA chunks into the staging buffer, detect END races, and copy data to the caller. Interrupt handling records CB7210 data-ready state, handles IFC events, delegates ISR1/ISR2 to NEC7210, updates read-ready state, and wakes waiters.

## Dependencies
The file depends on `fluke_gpib.h`, `gpibP.h`, NEC7210 helpers, Linux platform-device APIs, MMIO, DMAengine, DMA mapping, interrupts, delays, and module registration. It assumes a compatible device-tree node `flk,fgpib-4.0` with three memory resources and one IRQ.

## Integration Points
The common GPIB layer selects one of the registered interface names and calls attach/read/write/command/etc. The platform driver discovers the hardware object, while GPIB attach binds the selected board slot to that platform device. Pseudo IRQ support from the common layer supplements hardware IRQs for ATN/status polling.

## Risks
Attach failure paths do not consistently unmap or release resources already acquired. `fluke_attach_impl` contains a duplicated `return retval;` line after `fluke_generic_attach`. DMA read comments mention occasional corruption for DMA reads, which explains the hybrid interface. DMA mapping error handling is incomplete in places, and one failure path calls `dma_unmap_single(NULL, ...)`.

## Test/Build Signals
Build should resolve platform, DMAengine, NEC7210, and GPIB common symbols. Runtime signals include matching a `flk,fgpib-4.0` platform device, successful MMIO/IRQ/DMA acquisition, correct registration of all three interface names, working unaccelerated transfers without DMA, accelerated write chunking, END detection on reads, and clean module unload after detach.
