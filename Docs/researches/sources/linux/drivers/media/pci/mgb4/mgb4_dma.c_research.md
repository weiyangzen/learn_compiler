# Research: sources/linux/drivers/media/pci/mgb4/mgb4_dma.c

## Purpose
`mgb4_dma.c` wraps Linux dmaengine/XDMA transfers for MGB4 video input and output channels.

## Important APIs/Data Structures
Exports are `mgb4_dma_transfer`, `mgb4_dma_channel_init`, and `mgb4_dma_channel_free`. It uses `struct mgb4_dma_channel`, `dma_slave_config`, scatter-gather tables, completion `req_compl`, and separate C2H/H2C channel arrays in `struct mgb4_dev`.

## Control Flow
Channel init requests named DMA channels `c2h0..` and `h2c0..` and initializes completions. `mgb4_dma_transfer` configures direction and FPGA physical address, prepares a slave SG transfer, attaches a completion callback, submits, issues pending work, waits up to 10 seconds, and terminates on timeout. Free releases any requested channels.

## Dependencies
It depends on DMAengine, PCI device logging, XDMA channel names supplied by core platform-device setup, and MGB4 core constants.

## Integration Points
VIN and VOUT work handlers call `mgb4_dma_transfer` to move vb2 buffers between host memory and FPGA video FIFOs.

## Risks
Completions are reused per channel and must align with one outstanding transfer at a time. Timeout returns `-EIO` and terminates the channel, affecting streaming stability.

## Test/Build Signals
Runtime signals include successful DMA channel requests, completed transfers under streaming load, and no 10-second timeout errors.
