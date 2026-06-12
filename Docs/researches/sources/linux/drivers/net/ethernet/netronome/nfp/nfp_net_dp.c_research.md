# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_dp.c

## Purpose
Implements common datapath ring allocation, initialization, hardware configuration, cleanup, and small transmit/control helpers shared by NFP datapath variants. Variant-specific TX descriptor handling is delegated through `struct nfp_dp_ops`.

## Important APIs/Data Structures
- `nfp_net_rx_alloc_one()` allocates and DMA maps one RX buffer, using page frags without XDP and full pages with XDP.
- `nfp_net_tx_rings_prepare()`/`nfp_net_tx_rings_free()` allocate/free TX rings and optional TX completion writeback memory.
- `nfp_net_rx_rings_prepare()`/`nfp_net_rx_rings_free()` allocate/free RX rings and their page or XSK buffer arrays.
- `nfp_net_rx_ring_reset()` restores freelist geometry after device disable.
- `nfp_net_rx_ring_hw_cfg_write()`, `nfp_net_tx_ring_hw_cfg_write()`, and `nfp_net_vec_clear_ring_data()` write ring DMA/vector state to the control BAR.
- `nfp_net_tx()`, `__nfp_ctrl_tx()`, `nfp_ctrl_tx()`, and `nfp_net_vlan_strip()` are common netdev/control-path helpers.

## Control Flow
Prepare functions allocate ring arrays first, initialize each ring with vector/queue-controller pointers, allocate DMA descriptor memory, then allocate per-buffer resources. Failure paths unwind previously allocated rings and per-buffer state. RX allocation skips normal page buffers when an XSK pool is installed. Hardware configuration writes descriptor base, ring size, MSI-X vector, and optional TX writeback address.

## Dependencies
Uses the NFP control BAR definitions, queue-controller address macros, DMA mapping APIs, XDP RX queue registration, AF_XDP helpers via `nfp_net_xsk.h`, and datapath ops from `nfp_net_dp.h`.

## Integration Points
`nfp_net_init()` and ring reconfiguration paths call these prepare/free and hardware-write helpers. Netdev transmit uses `nfp_net_tx()` as a dispatcher into active datapath ops. Control traffic uses the first vector through `nfp_ctrl_tx()`. VLAN stripping feeds received skb metadata into the kernel VLAN acceleration API.

## Risks
RX rings intentionally keep one empty freelist slot; reset/free logic depends on that invariant. DMA sync/unmap sizes must match `fl_bufsz` and headroom definitions. XDP/XSK paths select different memory models and backing arrays, so incorrect pool detection can leak or free the wrong buffer type. Error unwinds are nested and must remain consistent with allocation order.

## Test/Build Signals
Compile signals include matching datapath ops and ring struct fields. Runtime validation includes successful interface open/close, ring reconfiguration, XDP attach/detach, AF_XDP pool setup, and absence of DMA mapping warnings or queue-controller pointer corruption.
