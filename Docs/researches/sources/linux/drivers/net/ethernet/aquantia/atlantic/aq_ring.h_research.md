# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ring.h

## Purpose
`aq_ring.h` defines the Atlantic software ring representation used between NIC, vector, PTP, and hardware layers. It describes RX page state, per-descriptor software metadata, ring statistics, ring type, queue/vector parameters, helpers for address and index math, and the ring API.

## Important APIs/Data Structures
- `AQ_XDP_HEADROOM` and `AQ_XDP_TAILROOM` define XDP buffer layout requirements.
- `struct aq_rxpage` stores a page, DMA address, order, and current page offset for RX recycling.
- `struct aq_ring_buff_s` is packed metadata for TX/RX descriptors: DMA address, RSS/hash/VLAN state, RX page data, SKB/XDP terminal pointers, TX context fields, flags, lengths, checksum/GSO/VLAN/error/LRO bits, and EOP linkage.
- `struct aq_ring_stats_rx_s` and `struct aq_ring_stats_tx_s` contain u64 synchronized software counters.
- `struct aq_ring_s` stores descriptor memory, software metadata, hardware/software head/tail indices, descriptor sizing, RX buffer layout, stats, DMA address, XDP RXQ info, and ring type.
- Inline helpers `aq_buf_vaddr()`, `aq_buf_daddr()`, `aq_ring_next_dx()`, and `aq_ring_avail_dx()` support fast datapath operations.

## Control Flow
The header has only inline helpers and declarations. Ring lifecycle and datapath control are implemented in `aq_ring.c`; hardware-specific descriptor programming is implemented in A0/B0 files.

## Dependencies
It includes `aq_common.h` and `aq_vec.h`, and relies on Linux page, DMA, SKB, XDP, netdevice, and u64 stats types through local/common headers.

## Integration Points
`aq_vec_s` contains per-TC TX/RX ring pairs. `aq_nic_s` stores a TX ring lookup table. PTP owns dedicated `aq_ring_s` instances. Hardware ops receive `aq_ring_s` and `aq_ring_param_s` to initialize/start/fill/receive/transmit descriptors.

## Risks
- `aq_ring_avail_dx()` leaves one descriptor empty to distinguish full from empty; callers must respect that invariant.
- `aq_ring_buff_s` overlays multiple roles in unions, so fields are meaningful only for the current descriptor state.
- `__packed` metadata and bitfields must stay compatible with compiler expectations and cache/layout assumptions.
- XDP buffer layout depends on headroom/tailroom matching `aq_ring_rx_alloc()` and XDP conversion helpers.

## Test/Build Signals
Build success checks that all users agree on structure fields and enum names. Runtime signals include correct ring wraparound behavior, queue stop/wake thresholds, RX page reuse counters, and stable stats reads through `u64_stats_sync`.
