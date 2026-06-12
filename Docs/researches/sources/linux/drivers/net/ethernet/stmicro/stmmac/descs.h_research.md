# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/descs.h

## Purpose
This header describes the classic DWMAC100/1000 normal, enhanced, and extended DMA descriptor layouts and bit definitions used by STMMAC descriptor operations.

## Important APIs/Data Structures
The central structures are `struct dma_desc`, `struct dma_extended_desc`, and `struct dma_edesc`. `dma_desc_to_edesc` converts from the embedded basic descriptor to the enhanced TBS descriptor container. The file defines RX status bits, TX status/control bits, buffer size masks, ring/chained descriptor bits, PTP extended status bits, and `TX_CIC_FULL` for checksum insertion.

## Control Flow
There is no runtime control flow. Descriptor operation implementations include this header and use the masks to interpret hardware completion status or prepare descriptors for DMA ownership.

## Dependencies
The header depends on kernel bit helpers and little-endian descriptor fields. It is included by common STMMAC headers and descriptor implementation files.

## Integration Points
Normal and enhanced descriptor handlers, ring/chained mode helpers, timestamping paths, RX checksum handling, VLAN/PTP status parsing, and TX checksum insertion all use these definitions.

## Risks
The bit layouts are hardware ABI. Confusing normal and enhanced descriptor fields can corrupt DMA operation because some bits live in different descriptor words. Extended timestamp status shares descriptor memory with packet classification metadata. Address and length masks impose maximum buffer sizes that higher layers must respect.

## Test/Build Signals
Compile all descriptor variants through `CONFIG_STMMAC_ETH`. Runtime tests should exercise normal/enhanced RX error decoding, TX error decoding, checksum insertion, VLAN/PTP status extraction, timestamped extended descriptors, and ring/chained end-of-ring bits.
