# Research: sources/linux/include/linux/timb_dma.h

## Purpose
Defines platform-data structures for the Timberdale FPGA DMA engine driver.

## Important APIs/Data Structures
`struct timb_dma_platform_data_channel` describes whether a channel is RX, video line stride, descriptor count, and descriptor element count. `struct timb_dma_platform_data` stores a channel count and up to 32 channel descriptors.

## Control Flow
Board or MFD code passes platform data to the DMA driver, which configures each hardware channel according to the static descriptors.

## Dependencies
The header is mostly self-contained, using `bool` and unsigned integer types from standard kernel include context.

## Integration Points
Timberdale MFD or board code and the Timberdale DMA engine driver share this contract.

## Risks
The fixed 32-channel array requires `nr_channels` bounds checking in consumers. Video-specific `bytes_per_line` must be zero for non-video channels to avoid misconfiguration.

## Test/Build Signals
Build Timberdale DMA users. Platform tests should validate channel enumeration, descriptor allocation sizing, RX/TX direction setup, and video stride handling.
