# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_dp.h

## Purpose
Declares common NFP datapath helpers and the operations table that abstracts NFD3 versus NFDK datapath implementations.

## Important APIs/Data Structures
- DMA inline helpers map, sync, and unmap RX buffers with NFP headroom/non-data offsets.
- `nfp_net_tx_full()`, `nfp_net_tx_xmit_more_flush()`, and `nfp_net_read_tx_cmpl()` handle TX ring capacity, batched pointer writes, and completion reads.
- `nfp_net_irq_unmask()` clears interrupt cause registers when auto-masking is not active.
- `enum nfp_nfd_version` identifies NFD3 and NFDK.
- `struct nfp_dp_ops` defines datapath variant hooks for NAPI poll, XSK poll, control poll, xmit, control TX, RX freelist fill, TX ring allocation/reset/free, per-buffer allocation/free, and debugfs descriptor printing.

## Control Flow
Most functions are inlines used by datapath hot paths. Public declarations connect common allocation/configuration code in `nfp_net_dp.c` with variant-specific implementations selected through `dp->ops`.

## Dependencies
Includes `nfp_net.h` for ring, vector, and datapath structures. Uses Linux DMA APIs, queue-controller helpers, and control BAR interrupt constants.

## Integration Points
All ring setup, NAPI polling, netdev transmit, debugfs descriptor printing, and XSK support route through this header. `nfp_net_xsk.c` checks `dp->ops->version` to reject unsupported AF_XDP configurations.

## Risks
The ops table is a central contract: missing or incompatible hooks break open/close, TX, RX, control traffic, or debugfs. Inline DMA helpers bake in buffer layout assumptions shared with RX parsing. `nfp_net_tx_full()` is based on host pointer copies and can conservatively stop TX even if hardware has freed descriptors.

## Test/Build Signals
Build signals include complete definitions of `nfp_nfd3_ops` and `nfp_nfdk_ops`. Runtime signals include working NAPI poll, TX completion, RX refill, interrupt unmasking, debugfs TX descriptor dumps, and correct behavior under XDP/XSK feature toggles.
