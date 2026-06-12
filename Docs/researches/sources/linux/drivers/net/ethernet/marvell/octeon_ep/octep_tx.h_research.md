# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_tx.h

## Purpose
This header defines PF transmit-side descriptor formats, offload metadata, queue state, and statistics. It is the contract between the netdev transmit path, TX queue resource management, and Octeon hardware input queue descriptors.

## Important APIs/Data Structures
Important structures are `struct octep_tx_sglist_desc`, `struct octep_tx_buffer`, `struct octep_iface_tx_stats`, `struct octep_iq_stats`, `struct octep_iq`, `struct octep_instr_hdr`, `struct tx_mdata`, and `struct octep_tx_desc_hw`. Important macros define send statuses, buffer types, SGL sizing, descriptor size, checksum/TSO offload bits, and `OCTEP_TX_IP_CSUM()`/`OCTEP_TX_TSO()` helpers. Static assertions lock SGL, instruction header, metadata, and descriptor sizes.

## Control Flow
The header defines how `octep_start_xmit()` constructs a descriptor. A descriptor points either directly at linear SKB data or at a gather list. Optional front data contains transmit metadata when firmware advertises offload support. Queue fields track host write, hardware read, flush, fill count, and doorbell threshold.

## Dependencies
It relies on Linux SKB, DMA, netdev queue, and fragment limits through including files. It is included by `octep_main.h` and used by both main TX enqueue code and `octep_tx.c` completion/resource code.

## Integration Points
Descriptor layout must match hardware and firmware expectations, especially `pkind`, `fsz`, `gsz`, `gather`, and `tx_mdata`. Queue stats are consumed by `get_stats64()` and ethtool. SGL sizing depends on `MAX_SKB_FRAGS`, so Linux networking configuration affects allocation size.

## Risks
Bitfield layout and endian conversion for `tx_mdata` must be consistent with hardware. SGL entries pack four lengths/pointers with reversed length indexing, making map/unmap symmetry fragile. Any change to descriptor size breaks coherent ring programming and hardware parsing.

## Test/Build Signals
Static assertions are strong compile-time checks. Runtime validation comes from successful TX of linear and fragmented SKBs, checksum/TSO offload behavior, DMA API cleanliness, and queue stop/wake behavior under load.
