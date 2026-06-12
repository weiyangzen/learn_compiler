# Research: sources/linux/drivers/media/pci/mgb4/mgb4_dma.h

## Purpose
`mgb4_dma.h` declares the MGB4 DMA transfer and channel lifecycle API.

## Important APIs/Data Structures
It declares `mgb4_dma_transfer`, `mgb4_dma_channel_init`, and `mgb4_dma_channel_free`. The transfer API takes an MGB4 device, channel index, direction flag, FPGA physical address, and scatter-gather table.

## Control Flow
Core initializes channels after XDMA platform registration. VIN/VOUT streaming paths issue transfers. Core removal frees channels after video devices are gone.

## Dependencies
It depends on `struct mgb4_dev`, Linux scatter-gather tables, and DMAengine-backed channels configured in core.

## Integration Points
Used by `mgb4_core.c`, `mgb4_vin.c`, and `mgb4_vout.c`.

## Risks
The header does not validate channel ranges or direction semantics; callers must select C2H for input and H2C for output consistently.

## Test/Build Signals
Compile-time signal is linkage with `mgb4_dma.c`; runtime signal is reliable vb2 buffer transfer completion.
