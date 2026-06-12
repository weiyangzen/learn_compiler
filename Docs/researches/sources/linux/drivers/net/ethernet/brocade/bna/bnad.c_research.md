# Research: sources/linux/drivers/net/ethernet/brocade/bna/bnad.c

## Purpose
`bnad.c` is the Linux netdev and PCI driver glue for the BNA hardware abstraction. It handles probe/remove, netdevice open/stop/transmit/configuration, IRQ allocation, NAPI receive processing, DMA mapping, queue cleanup, timers, firmware IOC enable/disable, and driver statistics aggregation.

## Important APIs/Data Structures
- Netdev entry points are assembled in `bnad_netdev_ops`: `bnad_open`, `bnad_stop`, `bnad_start_xmit`, `bnad_get_stats64`, `bnad_set_rx_mode`, `bnad_set_mac_address`, `bnad_change_mtu`, VLAN add/kill, feature changes, and optional netpoll.
- PCI/module entry points are `bnad_pci_probe`, `bnad_pci_remove`, `bnad_module_init`, and `bnad_module_exit`.
- Fast-path helpers include `bnad_txcmpl_process`, `bnad_tx_complete`, `bnad_rxq_refill_page`, `bnad_rxq_refill_skb`, `bnad_cq_process`, `bnad_napi_poll_rx`, and the MSI-X/INTx interrupt handlers.
- Resource and queue setup APIs exported through `bnad.h` include `bnad_setup_tx`, `bnad_destroy_tx`, `bnad_setup_rx`, `bnad_destroy_rx`, coalescing setters, VLAN restore, MAC set, default broadcast enable, and stats fill helpers.
- Main state lives in `struct bnad`: netdev, PCI device, BNA object, queue info, resource arrays, completions, locks, timers, MSI-X table, workqueue, VLAN bitmap, and debugfs state.

## Control Flow
- Probe loads firmware via `cna_get_firmware_buf`, allocates `net_device`, initializes PCI/MMIO/workqueue/netdev/debugfs resources, asks BNA for base and module resources, initializes BNA, enables MSI-X or falls back to INTx, allocates mailbox IRQ, starts IOC/firmware, initializes modules, obtains permanent MAC, and registers the netdev.
- `ndo_open` creates TX then RX objects through BNA resource requests and creation APIs, configures ENET MTU/pause, enables ENET, enables broadcast, restores VLANs, sets unicast MAC, and starts the stats timer.
- `ndo_stop` stops stats, disables ENET through a completion callback, destroys TX/RX, synchronizes mailbox IRQ, and returns.
- TX transmit validates SKBs, prepares checksum/TSO/VLAN work-item fields, DMA maps head/frags, fills BNA TX descriptors, updates producer index, and rings the TX doorbell. Completion unmaps DMA, frees SKBs, updates queue counters, wakes the queue when space returns, and acknowledges interrupts.
- RX NAPI processes CQ entries, selects the correct RCB, handles single or multi-buffer packets, unmaps DMA, builds skb or GRO frags, applies checksum/VLAN metadata, submits packets, clears completions, acknowledges/disables IRQ, and refills RX queues.
- Cleanup callbacks from BNA stall queues, disable posting, schedule workqueue cleanup, free pending DMA buffers, and signal BNA FSM completion.
- Timers drive IOC heartbeat/timeouts, dynamic interrupt moderation, and periodic hardware stats reads.

## Dependencies
- Includes Linux network, PCI, DMA, firmware, timer, workqueue, VLAN, checksum, GRO, module, and interrupt facilities through this file and `bnad.h`.
- Calls BNA APIs from `bna.h`/`bna_tx_rx.c` such as `bna_tx_create`, `bna_rx_create`, `bna_enet_enable`, `bna_ioceth_enable`, `bna_hw_stats_get`, and RX filter functions.
- Calls firmware/IOC helpers such as `bfa_nw_ioc_timeout`, `bfa_nw_ioc_hb_check`, and message/interrupt helpers.
- Uses firmware constants from `cna.h` and firmware loading from `cna_fwimg.c`.

## Integration Points
- Registers as a PCI driver for Brocade CT and CT2 Ethernet devices and as a netdev named `bna`.
- Connects BNA callbacks to Linux actions: TX stall/resume/cleanup, RX post/stall/cleanup, link carrier updates, mailbox IRQ enable/disable, and completion signaling.
- Supplies ethtool operations via `bnad_set_ethtool_ops` and debugfs via `bnad_debugfs_init/uninit`.
- Shares stats helpers with `bnad_ethtool.c` and debug support with `bnad_debugfs.c`.

## Risks
- Locking is split between `conf_mutex` for configuration and `bna_lock` for state-machine/hardware access; incorrect ordering can deadlock or race with IRQ/NAPI callbacks.
- TX DMA error unwind must unmap exactly the descriptors already mapped; descriptor/vector index errors can leak DMA mappings or free active SKBs.
- RX completion processing depends on the CQ valid bit memory barrier and multi-buffer EOP handling; stale reads or incomplete completion chains can corrupt SKBs or drop packets.
- MSI-X fallback and queue-count adjustment are complex; vector count calculations must match TX/RX object setup and interrupt registration.
- Some error paths return probe success even after IOC initialization failure, leaving a registered-looking PCI device without fully initialized netdev state.
- Runtime feature changes such as MTU over 4K on CT2, ring resizing, VLAN strip toggles, and DIM enable/disable rebuild or mutate active queues.

## Test/Build Signals
- Build signals include successful module compile with BNA/BFI symbols and no netdev API signature mismatch.
- Probe/remove tests should cover CT and CT2 IDs, firmware load failure, MSI-X success/partial/failure, mailbox IRQ allocation failure, and register_netdev failure.
- Runtime tests should cover open/stop loops, traffic TX/RX, VLAN add/remove, multicast/promiscuous/allmulti changes, MTU changes across 4096-byte frame boundary on CT2, ringparam changes, coalescing changes, and ethtool stats reads under traffic.
- Stress signals include no DMA mapping leaks, no stuck completions, no NAPI scheduling after RX teardown, and clean IRQ synchronization during stop/remove.
