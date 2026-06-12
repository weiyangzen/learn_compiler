# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/enh_desc.c

## Purpose
This file implements enhanced/alternate descriptor operations for older GMAC cores. It handles TX/RX descriptor status, error accounting, checksum offload interpretation, extended RX status including PTP metadata, descriptor initialization, ownership, TX preparation, timestamps, ring display, address setup, and clearing.

## Important APIs/Data Structures
- `enh_desc_ops` exports the enhanced descriptor callback table.
- `struct dma_desc` is used for basic descriptors; `struct dma_extended_desc` is used when advanced timestamp/status descriptors are enabled.
- Error counters are accumulated in `struct stmmac_extra_stats`.
- Helper functions from `descs_com.h` encode ring versus chain layout details.

## Control Flow
- TX status checks ownership, last segment, error summary, then increments per-error counters and flushes the TX FIFO for certain errors.
- RX status checks ownership, last descriptor, error summary, checksum offload state, filtering failures, VLAN tags, and length/CRC/MII errors.
- Initialization sets OWN, buffer sizes, ring/chain end bits, and optional RX interrupt suppression.
- TX preparation sets buffer length, first/last flags, checksum insertion, and OWN with a DMA write barrier when handing the first descriptor to hardware.
- Timestamp access reads either extended descriptor timestamp words or basic descriptor timestamp words depending on advanced timestamp support.

## Dependencies
- Includes `common.h` and `descs_com.h`.
- Uses endian conversion, `FIELD_GET`, `u32_replace_bits`, and DMA barriers.
- `dwmac_dma_flush_tx_fifo()` is used to recover from some TX descriptor errors.

## Integration Points
- `hwif.c` selects this table for GMAC/MAC100 when platform data requests enhanced descriptors.
- Generic TX/RX and ethtool stats paths consume the returned status values and counters.
- Extended RX status feeds PTP and protocol diagnostic stats exposed by `stmmac_ethtool.c`.

## Risks
- Extended descriptor use is gated by core version; selecting it on unsupported cores can corrupt descriptor interpretation.
- Error summary and checksum bits have hardware quirks; the code intentionally handles payload checksum errors that set ES.
- Ring/chain preservation in `release_tx_desc()` must keep end-of-ring metadata while clearing reused words.

## Test/Build Signals
- Compile coverage comes from GMAC builds with enhanced descriptor support.
- Runtime signals include packet TX/RX, checksum offload behavior, PTP timestamp reception, extended stats increments, VLAN counters, and FIFO recovery on TX errors.
