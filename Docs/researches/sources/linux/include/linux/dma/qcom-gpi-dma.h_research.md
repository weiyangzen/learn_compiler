# Research: sources/linux/include/linux/dma/qcom-gpi-dma.h

## Purpose
This header defines Qualcomm GPI DMA peripheral configuration for SPI and I2C transfers.

## Important APIs/Data Structures
`enum spi_transfer_cmd` identifies SPI TX, RX, duplex, chip-select assert/deassert, and delay commands. `struct gpi_spi_config` stores loopback, clock polarity/phase, packing, word length, chip select, fragmented transfer flag, command, and timing fields. `enum i2c_op` defines I2C write, read, and write-read operations. `struct gpi_i2c_config` stores addressing, operation, stretch, packing, length, and flags.

## Control Flow
SPI or I2C controller drivers attach these configuration structures to DMA descriptors or peripheral config so the GPI DMA engine can emit protocol-aware transfer elements.

## Dependencies
It depends on Qualcomm GPI DMA implementation and peripheral controller drivers that know the protocol semantics.

## Integration Points
The header is the protocol-specific contract between SPI/I2C controllers and the shared GPI DMA engine.

## Risks
Incorrect command, word length, address, or fragmented-transfer flags can corrupt bus transactions. Timing fields must match controller and target device requirements.

## Test/Build Signals
Signals include Qualcomm SPI/I2C DMA builds, TX/RX/duplex SPI transfers, I2C read/write/write-read transactions, chip-select timing, and fallback behavior when DMA config is invalid.
