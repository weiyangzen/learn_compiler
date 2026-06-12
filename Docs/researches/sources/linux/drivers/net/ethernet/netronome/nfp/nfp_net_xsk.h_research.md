# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.h

## Purpose
Declares AF_XDP helper interfaces and simple ring-space predicates for NFP net datapath code.

## Important APIs/Data Structures
- `NFP_NET_XSK_TX_BATCH` sets the XSK TX batch size.
- `nfp_net_has_xsk_pool_slow()` checks whether an XDP program and XSK pool are present on a queue.
- `nfp_net_rx_space()` and `nfp_net_tx_space()` compute one-empty-slot ring capacity.
- Declares XSK RX buffer stash/free/drop, RX freelist fill, pool setup, and wakeup functions.

## Control Flow
The inline helpers are used in ring allocation/refill paths to decide whether a queue should use normal page buffers or XSK buffers and how much ring space remains.

## Dependencies
Includes AF_XDP socket driver declarations and relies on NFP ring/datapath structures from includers.

## Integration Points
`nfp_net_dp.c` calls the pool detection helper when allocating/freeing RX rings. XSK implementation code in `nfp_net_xsk.c` provides the declared functions. Datapath poll code can use the ring-space helpers for RX refill and TX batching.

## Risks
`nfp_net_has_xsk_pool_slow()` requires both an XDP program and a pool; changing that condition affects allocation type and memory model. Ring-space helpers assume monotonically increasing software pointers with one reserved empty descriptor.

## Test/Build Signals
Build signals include declarations matching the implementation. Runtime signals include correct switch between normal and XSK RX backing arrays, no off-by-one ring fill, and XSK pool setup/wakeup paths compiling into the netdev XDP operations.
