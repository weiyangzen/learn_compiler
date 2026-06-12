# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_descs.c

## Purpose
This file implements descriptor operations for XGMAC2 DMA descriptors. It translates hardware descriptor words into STMMAC TX/RX status codes, prepares normal and TSO transmit descriptors, handles RX ownership, timestamps, VLAN context descriptors, RSS hash extraction, split header length extraction, secondary buffer addresses, source address insertion, and TBS metadata.

## Important APIs/Data Structures
- `dwxgmac210_desc_ops` exports the XGMAC descriptor callback table.
- `struct dma_desc` is the four-word descriptor used for normal XGMAC descriptors.
- `struct dma_edesc` is used for extended TBS metadata through `set_tbs()`.
- Status return values include `tx_done`, `tx_dma_own`, `tx_not_ls`, `dma_own`, `discard_frame`, `rx_not_ls`, and `good_frame`.

## Control Flow
- RX/TX status first checks ownership, then context/last-descriptor/error bits.
- TX preparation fills buffer lengths, frame length, checksum insertion, first/last flags, TSO fields when applicable, and finally sets OWN after a DMA write barrier for first descriptors handed to hardware.
- RX timestamp validation checks context descriptor state, timestamp available bits, and all-ones corruption markers.
- VLAN insertion creates context descriptors carrying outer and optional inner VLAN tags.
- RSS hash extraction returns L3 or L4 hash type based on `L34T` packet classification when the RSS valid bit is present.

## Dependencies
- Includes `common.h` and `dwxgmac2.h` for descriptor formats and shared STMMAC status values.
- Uses endian helpers, DMA barriers, `FIELD_GET`, and `FIELD_PREP`.
- Consumed by the generic STMMAC TX/RX paths through `stmmac_desc_ops` callbacks.

## Integration Points
- Selected by `hwif.c` for XGMAC and XLGMAC entries.
- Called from transmit, receive, timestamp, RSS, VLAN, and TBS paths through macros in `hwif.h`.
- Works with DMA programming in `dwxgmac2_dma.c`, which starts channels and sets descriptor rings.

## Risks
- Ownership bit ordering is critical; missing the DMA write barrier before first-descriptor OWN can expose partially built frames to DMA.
- Timestamp handling depends on the next context descriptor and may report unavailable timestamps until DMA writes it.
- VLAN and TBS context descriptor fields overlap with normal descriptor fields, so callers must sequence context descriptors correctly.
- `get_tx_timestamp_status()` returns unsupported, so TX timestamps are retrieved via MAC timestamp registers rather than descriptor status.

## Test/Build Signals
- Build coverage requires `dwxgmac210_desc_ops` to satisfy every callback used by XGMAC paths.
- Runtime signals include successful TX completion, RX frame acceptance/drop behavior, checksum offload, VLAN insertion/extraction, RSS hash delivery, TSO segmentation, and TBS scheduling.
- Descriptor ring dumps or packet tests on XGMAC hardware are the primary validation path.
