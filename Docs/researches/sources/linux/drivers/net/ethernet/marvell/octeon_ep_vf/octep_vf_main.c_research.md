# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.c

## Purpose
This file is the VF driver entry point. It registers the VF PCI driver, probes/removes VF devices, selects chip-specific hardware ops, sets up the PF/VF mailbox, configures netdev features from firmware info, manages open/stop lifecycle, handles MSI-X/NAPI, transmits packets, and provides mailbox-backed MAC/MTU/link/offload operations.

## Important APIs/Data Structures
Important public APIs are `octep_vf_device_setup()`, `octep_vf_get_if_stats()`, and `octep_vf_get_link_info()`. Key local APIs include `octep_vf_open()`, `octep_vf_stop()`, `octep_vf_start_xmit()`, `octep_vf_set_mac()`, `octep_vf_change_mtu()`, `octep_vf_set_features()`, `octep_vf_probe()`, and `octep_vf_remove()`. Central structures are `struct octep_vf_device`, `struct octep_vf_ioq_vector`, `struct net_device_ops`, and the PCI ID table.

## Control Flow
Module init registers the PCI driver. Probe enables PCI and DMA, maps BAR0 through `octep_vf_device_setup()`, initializes TX timeout work, installs netdev and ethtool ops, sets up the VF mailbox, negotiates mailbox version, gets firmware info, derives netdev features, fetches the MAC, and registers the netdev. Open resets and allocates queues, configures MSI-X and NAPI, asks PF to enable RX/link, enables hardware queues/interrupts, credits OQs, and starts carrier when link is up. Stop disables carrier/TX, asks PF to disable link/RX, tears down interrupts/NAPI/queues, and resets hardware queues.

## Dependencies
It depends on Linux PCI, AER include, netdevice, rtnl, DMA, MSI-X, NAPI, workqueue, and SKB APIs. Internal dependencies are VF config/main headers, TX/RX queue implementations, mailbox, ethtool, and chip-specific setup files.

## Integration Points
The VF mailbox is the main integration with the PF: MAC, MTU, link, RX state, firmware info, stats, and offloads all route through `octep_vf_mbox.c`. TX/RX queue files provide resource setup and completion/receive processing. Chip ops abstract CN9K vs CNXK register programming.

## Risks
The transmit DMA error path rings the doorbell after freeing the SKB, so descriptor/fill-count state should be checked carefully. In the SGL unwind path, length indexes differ from the mapping path, which may cause incorrect DMA unmap lengths. `octep_vf_get_mac_addr()` return value is ignored during probe. Open failure unwinding must keep NAPI, IRQ, and queue allocation states consistent.

## Test/Build Signals
Build signals include linking all VF objects into `octeon_ep_vf.o`. Runtime signals include successful PCI probe, mailbox version negotiation, firmware info retrieval, netdev registration, open/stop cycles, TX/RX traffic, feature toggles, MAC/MTU changes, ethtool stats, and remove-time `DEV_REMOVE` notification.
