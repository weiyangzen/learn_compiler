# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_main.c

## Purpose
This file is the PF driver entry point for the Marvell Octeon endpoint NIC. It registers the PCI driver, owns probe/remove, allocates the netdev, wires netdev operations, manages MSI-X/NAPI, opens and stops IO queues, handles SR-IOV VF administration, and coordinates firmware control mailbox, PF/VF mailbox, heartbeat, and interrupt polling work.

## Important APIs/Data Structures
Key exported API is `octep_device_setup()`, which maps MMIO regions, selects CN9K or CNXK PF hardware operations, initializes the control mailbox, and starts non-IOQ interrupt polling. Important local APIs include `octep_open()`, `octep_stop()`, `octep_start_xmit()`, `octep_get_stats64()`, `octep_set_mac()`, `octep_change_mtu()`, `octep_set_features()`, `octep_sriov_configure()`, and the PCI `octep_probe()`/`octep_remove()` handlers. The file centers on `struct octep_device`, `struct octep_ioq_vector`, `struct pci_driver`, and `struct net_device_ops`.

## Control Flow
Module init creates the single-thread `octep_wq` and registers `octep_driver`. Probe enables PCI, sets a 64-bit DMA mask, requests BAR regions, verifies firmware readiness via vendor capability, allocates `alloc_etherdev_mq()`, runs device setup, sets up PF/VF mailboxes, fetches firmware info, initializes features/MTU/MAC, and registers the netdev. `ndo_open` resets queues, allocates IQ/OQ resources, configures IRQs, adds/enables NAPI, asks firmware to enable RX/link, enables hardware queues/interrupts, credits OQs, and raises carrier if firmware reports link up. `ndo_stop` disables firmware link/RX, stops carrier and TX queues, disables interrupts/NAPI, frees IRQ and queue resources, then resumes non-IOQ polling.

## Dependencies
It depends on Linux PCI, netdevice, rtnl, etherdevice, DMA, workqueue, MSI-X, and NAPI APIs. Internal dependencies are `octep_config.h`, `octep_main.h`, `octep_ctrl_net.h`, and `octep_pfvf_mbox.h`; actual queue allocation and packet completion are delegated to `octep_tx.c` and `octep_rx.c`, while chip operations are installed by the CN9K/CNXK PF setup files.

## Integration Points
The netdev ops table links this file to the kernel networking stack. `octep_start_xmit()` produces `struct octep_tx_desc_hw` descriptors consumed by hardware and completed by `octep_iq_process_completions()`. `octep_napi_poll()` joins TX completion and RX packet processing. PF/VF functions expose VF MAC configuration through rtnetlink and mailbox workers. Firmware control mailbox calls synchronize link, MTU, MAC, offload state, stats, and heartbeat.

## Risks
Probe and open paths have many staged resources, so unwinding order is critical. `octep_start_xmit()` drops SKBs on DMA mapping failure while returning `NETDEV_TX_OK`, so error accounting is limited. Feature changes trust firmware capability masks and must remain in sync with descriptor metadata layout. Heartbeat timeout closes the netdev from workqueue context under RTNL; stale work or mailbox state can race with remove if cancellation order changes. The file also frees all `oct->mbox[]` entries before `octep_delete_pfvf_mbox()`, which makes duplicate ownership worth auditing.

## Test/Build Signals
Build coverage comes from compiling the PF driver with its chip, queue, control mailbox, PF/VF mailbox, and ethtool objects. Runtime signals include probe logs, firmware-ready deferral, MSI-X allocation logs, netdev registration, `ndo_open`/`ndo_stop` logs, NAPI operation, link carrier transitions, SR-IOV enable/disable paths, and heartbeat miss handling.
