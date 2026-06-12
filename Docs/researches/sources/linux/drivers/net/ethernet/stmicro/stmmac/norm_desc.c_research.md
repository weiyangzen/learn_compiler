# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/norm_desc.c

## Purpose
This file implements normal descriptor operations for older STMMAC/GMAC hardware. It handles descriptor ownership, TX/RX status decoding, error statistics, ring/chain initialization, TX descriptor preparation, timestamp extraction, ring display, DMA address setup, and clearing.

## Important APIs/Data Structures
- `ndesc_ops` exports the normal descriptor callback table.
- `struct dma_desc` carries normal descriptor words.
- `struct stmmac_extra_stats` receives error and VLAN counters.
- Ring/chain helper functions from `descs_com.h` preserve descriptor layout differences.

## Control Flow
- TX status checks OWN, last segment, error summary, collision/carrier/underflow bits, VLAN, and deferred state.
- RX status checks OWN, last descriptor, error summary, descriptor/filter/overflow/checksum/collision/CRC/MII/length errors, and VLAN state.
- Initialization sets RX OWN, buffer size, ring/chain metadata, and optional RX interrupt disable.
- TX preparation updates first/last flags, checksum insertion, length, and optionally OWN.
- Timestamp functions use descriptor words 2 and 3 for seconds/nanoseconds and reject all-ones corrupted RX timestamps.

## Dependencies
- Includes `common.h` and `descs_com.h`.
- Uses endian helpers, `FIELD_GET`, `u32_replace_bits`, and STMMAC descriptor constants.
- Selected through `hwif.c` when enhanced descriptors are not requested.

## Integration Points
- Generic TX/RX code calls this through `stmmac_desc_ops`.
- Ring and chain mode operations decide how descriptor link/end bits are encoded.
- Ettool stats expose counters updated by this file.

## Risks
- This descriptor format supports fewer offloads than enhanced/XGMAC descriptors; higher layers must not call unsupported callbacks.
- `set_addr()` writes a DMA address into `des2`, so it assumes address width/layout expected by older normal descriptors.
- Ring metadata must survive descriptor clearing and reuse.

## Test/Build Signals
- Build coverage comes from MAC100/GMAC configurations without enhanced descriptors.
- Runtime signals include basic TX/RX, checksum offload type-1 frame length adjustment, timestamp delivery, VLAN/error stats, and descriptor ring display output.
