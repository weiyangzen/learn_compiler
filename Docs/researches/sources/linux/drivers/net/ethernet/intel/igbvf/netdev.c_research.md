# Research: sources/linux/drivers/net/ethernet/intel/igbvf/netdev.c

## Purpose
This is the main runtime file for the `igbvf` virtual-function network driver. It registers the PCI driver, creates and registers the netdev, manages device open/close/reset/remove, allocates one Tx and one Rx ring, configures interrupts, runs NAPI Rx, implements Tx mapping and descriptor queueing, handles mailbox-backed MAC/VLAN/multicast/MTU operations, updates stats, manages watchdog link state, and provides power-management and PCI error-recovery callbacks.

## Important APIs/Data Structures
The central state is `struct igbvf_adapter` with its `net_device`, `pci_dev`, `e1000_hw`, Tx/Rx rings, timers, work items, state bits, stats, VLAN bitmap, and MSI-X entries. `struct igbvf_ring` contains descriptor memory, buffer info, DMA address, indices, NAPI state, interrupt masks, and moderation fields. Public cross-file functions include `igbvf_up`, `igbvf_down`, `igbvf_reinit_locked`, `igbvf_setup_tx_resources`, `igbvf_setup_rx_resources`, `igbvf_free_tx_resources`, `igbvf_free_rx_resources`, and `igbvf_update_stats`.

Important static tables and callbacks include `igbvf_info_tbl`, `igbvf_netdev_ops`, `igbvf_err_handler`, `igbvf_pci_tbl`, `igbvf_pm_ops`, and the `pci_driver` instance. The file also defines module init/exit through `igbvf_init_module` and `igbvf_exit_module`.

## Control Flow
Probe enables PCI memory access, sets DMA masks, maps BAR0, initializes adapter state and hardware operation tables, allocates queues, sets netdev features and ethtool ops, negotiates/reset through the PF mailbox, chooses or randomizes the MAC address, initializes timers/work, sets default ring sizes, resets hardware, registers the netdev, and initializes base counter values. Remove reverses this by stopping timers/work, unregistering netdev, disabling interrupts, deleting NAPI, freeing rings, unmapping registers, releasing PCI regions, and freeing the netdev.

Open allocates Tx and Rx resources, configures rings before IRQ registration, requests MSI-X IRQs, enables NAPI and interrupts, and starts the watchdog. Close brings the adapter down, frees IRQs, and frees ring resources. `igbvf_up` configures Rx/Tx, clears down state, enables NAPI and IRQs, and starts link polling. `igbvf_down` disables queues, stops carrier and Tx queue, disables NAPI/IRQs/timer, records stats, resets hardware, and cleans rings.

The Rx NAPI path calls `igbvf_clean_rx_irq`, which walks completed descriptors, unmaps DMA, handles header split/page fragments, stitches multi-descriptor packets, drops frame errors, performs checksum offload accounting, inserts VLAN tags for active VLANs, and submits skbs via GRO. The Tx path validates descriptor space, prepares TSO or checksum context descriptors, maps skb head/fragments for DMA, writes advanced Tx descriptors, updates the hardware tail, and reclaims completed descriptors in the MSI-X Tx interrupt.

## Dependencies
The file depends on many Linux networking, PCI, DMA, NAPI, VLAN, checksum, module, PM, and error-recovery APIs. Local dependencies are `igbvf.h`, which brings in `vf.h`, register macros, descriptor formats, and hardware operation tables. It calls VF mailbox/MAC operations through `hw->mac.ops` and `hw->mbx.ops`, initialized by `vf.c` and `mbx.c`.

## Integration Points
This file integrates the VF driver with the kernel PCI subsystem, netdevice subsystem, NAPI, MSI-X interrupt handling, ethtool setup, VLAN callbacks, PM callbacks, PCI AER/ERS recovery, and module loading. It is the consumer of `vf.c` hardware operations and `mbx.c` mailbox transport, and the provider of runtime functions used by `ethtool.c`.

## Risks
Resource lifetime is the main risk: IRQs can fire during setup, NAPI owns the Rx ring, ethtool can resize live rings, and reset work can run from watchdog or Tx timeout contexts. Mailbox operations must be serialized with `hw->mbx_lock`, and PF reset/timeouts can force local reset. Tx mapping rollback must correctly unmap partial DMA maps. Rx page reuse and header split depend on page reference counts and DMA state. The single-queue assumption appears in queue allocation, vector assignment, and netdev Tx path, so multi-queue expansion would be invasive.

## Test/Build Signals
Build coverage requires `CONFIG_IGBVF`, PCI, MSI-X, netdevice, VLAN, and PM APIs. Runtime signals include successful module load/probe for supported VF PCI IDs, netdev registration, open/close traffic, Tx/Rx checksums and TSO, VLAN add/remove, MTU changes up to `MAX_STD_JUMBO_FRAME_SIZE`, ethtool stats, link up/down watchdog behavior, PF reset recovery, suspend/resume, and PCI error-recovery callbacks.
