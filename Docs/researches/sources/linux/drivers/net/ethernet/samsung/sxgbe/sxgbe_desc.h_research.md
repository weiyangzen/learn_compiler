# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.h

## Purpose
`sxgbe_desc.h` defines Samsung SXGBE DMA descriptor layouts and the descriptor operation interface used by the driver.

## Important APIs/Data Structures
- `SXGBE_DESC_SIZE_BYTES` defines the 16-byte descriptor size used by DMA ring setup.
- `enum tdes_csum_insertion` defines TX checksum insertion modes.
- `struct sxgbe_tx_norm_desc` maps TX normal descriptor read and write-back formats.
- `struct sxgbe_rx_norm_desc` maps RX normal descriptor read and write-back formats.
- `struct sxgbe_tx_ctxt_desc` and `struct sxgbe_rx_ctxt_desc` define TX/RX context descriptors for MSS, VLAN, timestamps, and PTP metadata.
- `struct sxgbe_desc_ops` declares all descriptor callbacks implemented by `sxgbe_desc.c`.

## Control Flow
The header has no executable flow. It encodes the descriptor states that runtime code moves through: software fills read-format descriptors, sets ownership, hardware writes back status fields, and driver callbacks read or clear those fields.

## Dependencies
It depends on integer bitfield support and a forward declaration of `struct sxgbe_extra_stats`. The operation table is integrated with `sxgbe_common.h` through `struct sxgbe_ops`.

## Integration Points
`sxgbe_dma.c` uses `SXGBE_DESC_SIZE_BYTES` when programming tail pointers. `sxgbe_desc.c` implements the operations declared here. Main TX/RX code outside this work item uses the descriptor structures for ring allocation and DMA descriptor access.

## Risks
The hardware ABI is represented with C bitfields, making endianness, compiler layout, and field width correctness critical. The RX read descriptor defines `buf2_addr` as a 62-bit bitfield inside a 64-bit region, so address handling must match hardware alignment requirements. Any change to descriptor size breaks DMA ring register programming.

## Test/Build Signals
Compile-time signals include all descriptor users agreeing on structure definitions and operation signatures. Runtime signals include correct ownership transitions, descriptor ring length/tail programming, TX/RX completion, context descriptor timestamp handling, and no DMA descriptor format errors.
