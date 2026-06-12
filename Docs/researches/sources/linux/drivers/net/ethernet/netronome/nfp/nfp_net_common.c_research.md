# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_common.c

## Purpose
This file implements common NFP vNIC/netdev behavior shared by PF/VF and NFD3/NFDK datapaths: firmware reconfiguration, mailbox helpers, interrupts, TLS fallback bookkeeping, ring open/close/reconfiguration, netdev ops, RSS/coalescing, multicast/VLAN/flow steering, XDP setup, allocation, initialization, and cleanup.

## Important APIs and Data Structures
- Public functions include `nfp_net_alloc()`, `nfp_net_free()`, `nfp_net_init()`, `nfp_net_clean()`, `nfp_ctrl_open()`, `nfp_ctrl_close()`, `nfp_net_reconfig()`, mailbox helpers, IRQ helpers, RSS writers, TLS helpers, ring reconfig, and flow-steering add/delete.
- `nfp_nfd3_netdev_ops` and `nfp_nfdk_netdev_ops` expose netdev operations for the two datapath ABIs.
- Internal state relies on `struct nfp_net`, `struct nfp_net_dp`, `struct nfp_net_r_vector`, mailbox async entries, and flow-steering entries from `nfp_net.h`.

## Control Flow
Firmware reconfiguration serializes synchronous callers with `bar_lock` and `reconfig_lock`, merges asynchronous posted requests, writes update bits to the control BAR, kicks QCP, and polls or times out on firmware acknowledgment. Mailbox helpers validate TLV mailbox size, write command/data, invoke reconfig, and return firmware status.

Open allocates auxiliary and per-ring IRQs, prepares RX/TX rings, assigns rings to vectors, configures firmware control BAR state, fills freelists, enables NAPI/IRQs, wakes TX queues, and reads link status. Close disables stack traffic, syncs multicast removal, disables firmware/rings, resets rings, frees IRQs and DMA resources, and handles control-vNIC tasklets separately.

Ring reconfiguration clones datapath state, validates XDP/XSK constraints, prepares new rings/vectors, stops the old device, swaps datapath snapshots, attempts firmware enable, restores the old configuration on failure, frees old resources, and reopens the stack.

Netdev operations handle MTU changes, VLAN filter mailbox commands, multicast filter sync, feature toggles, stats aggregation, MAC updates, bridge VEPA/VEB settings, XDP driver/hardware/XSK setup, UDP tunnel port sync, and flow-steering mailbox programming.

## Dependencies
It depends heavily on Linux netdev, ethtool, PCI/MSI-X, NAPI, XDP/XSK, TLS, XFRM, VLAN, bridge, VXLAN, DIM, workqueue, and DMA APIs. Internal dependencies include app, port, SR-IOV, crypto/TLS/IPsec, NFP control register definitions, datapath ops, and NFP device info.

## Integration Points
`nfp_main.c` calls allocation/init/cleanup via net PCI probe paths. `nfp_net.h` declares the APIs. NFDK-specific functions are selected through `nn->dp.ops`; NFD3 equivalents are selected similarly. App callbacks are used for TC/BPF/XDP offload, SR-IOV netdev ops, MTU validation, and control-vNIC behavior.

## Risks
Reconfiguration is concurrency-sensitive: synchronous, asynchronous, timer, mailbox, and posted update paths share state. Open/close and ring reconfig must preserve ordering between Linux stack quiesce, firmware disable, DMA teardown, and IRQ/NAPI state. XDP changes alter RX DMA direction and TX ring counts. Feature negotiation must match firmware capability masks to avoid enabling unsupported offloads. Flow-steering and multicast async mailbox work can race with teardown if not flushed.

## Test and Build Signals
Signals include successful data and control vNIC open/close, MTU/ring/XDP/XSK reconfiguration, RSS/coalesce updates, link state interrupts, multicast and VLAN filter programming, TLS/IPsec paths, flow steering add/delete, bridge mode changes, UDP tunnel sync, and clean `nfp_net_clean()` with posted reconfig drained.
