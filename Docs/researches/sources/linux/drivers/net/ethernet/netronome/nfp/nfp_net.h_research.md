# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net.h

## Purpose
This header defines the shared NFP netdev/vNIC datapath and control-plane data structures, descriptor formats, BAR/QCP helpers, and function prototypes used by both NFD3 and NFDK paths.

## Important APIs and Data Structures
- `struct nfp_net_tx_ring`, `struct nfp_net_rx_ring`, and `struct nfp_net_r_vector` model TX/RX rings, DMA buffers, IRQ/NAPI/tasklet vectors, XDP/XSK state, and per-vector stats.
- `struct nfp_net_dp` is the datapath configuration snapshot used for ring reconfiguration.
- `struct nfp_net` is the vNIC object containing firmware caps, RSS, IRQs, locks, BAR pointers, TLS/IPsec state, mailbox state, flow steering, app/port links, and netdev state.
- RX descriptor flags and `struct nfp_meta_parsed` define metadata consumed by datapath code.
- BAR helpers `nn_read*()`/`nn_write*()`, QCP helpers, and lock helpers centralize MMIO access and serialization.
- Prototypes declare allocation, initialization, reconfiguration, mailbox, IRQ, TLS, ring, flow-steering, and debugfs helpers.

## Control Flow
Inline helpers perform MMIO, QCP pointer operations, netdev type checks, control locking, and small validation such as coalescing parameter range. The larger lifecycle and datapath flows are implemented by C files in this subset.

## Dependencies
It depends on Linux netdevice, PCI, interrupts, DIM, semaphores, workqueues, XDP, and the generated/control register definitions in `nfp_net_ctrl.h`.

## Integration Points
`nfp_net_common.c` implements most declared common functions. `nfdk/dp.c` and `nfdk/rings.c` use the ring/vector/datapath structures directly. `nfp_app.c`, `nfp_main.c`, and devlink/hwmon code reach vNIC/PF state through these definitions.

## Risks
This is a high-blast-radius header. Ring pointer arithmetic assumes power-of-two counts via `D_IDX`. BAR helpers are raw MMIO and must be used with correct offsets/locks. `struct nfp_net_dp` swapping during reconfiguration depends on fields being copied and cleared precisely.

## Test and Build Signals
Compile coverage of PF, VF, NFD3, NFDK, XDP/XSK, TLS, IPsec, and debugfs configurations is important. Runtime signals include stable ring reconfiguration, stats reads without seqlock warnings, successful mailbox/reconfig operations, and correct netdev type detection.
