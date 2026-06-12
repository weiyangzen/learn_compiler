# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_netvf_main.c

## Purpose
Implements the PCI virtual-function driver entry points for NFP net devices. It probes VF PCI IDs, maps control and queue BARs, validates firmware ABI, allocates one NFP netdev, assigns interrupts, initializes the datapath, creates debugfs, and removes all VF resources.

## Important APIs/Data Structures
- `struct nfp_net_vf` stores the VF's `nfp_net`, MSI-X entries, optional shared queue BAR mapping, and debugfs directory.
- `nfp_netvf_pci_probe()` is the VF probe path.
- `nfp_netvf_pci_remove()` is used for remove and shutdown.
- `nfp_netvf_get_mac_addr()` reads the firmware-provided MAC from the control BAR or generates a random address.
- `nfp_netvf_pci_driver` registers the VF PCI driver and ID table.

## Control Flow
Probe allocates VF state, enables PCI memory, requests regions, sets DMA mask, maps the control BAR, validates firmware ABI/version, selects queue stride and BAR layout, sizes queue mappings, allocates `nfp_net`, maps TX/RX queues either as one overlapping mapping or separate mappings, reads MAC, allocates MSI-X vectors, initializes NFP net state, and creates debugfs. Error labels unwind each mapped/allocated resource. Remove cleans debugfs/netdev, disables IRQs, unmaps queues/control BAR, frees netdev/VF state, and releases PCI resources.

## Dependencies
Uses PCI, DMA mask, ioremap/iounmap, NFP device info, control BAR definitions, NFP net allocation/init/cleanup/IRQ helpers, and debugfs helpers.

## Integration Points
This file is the VF counterpart to PF probing in `nfp_net_main.c`, but without app/devlink/shared-buffer orchestration. It shares `nfp_net_init()`, queue stride/version logic, debugfs queue reporting, and the generic NFP datapath.

## Risks
BAR sizing must account for firmware-reported start queues, stride, and resource length. Legacy firmware uses separate TX/RX BARs and lacks VF isolation. Error unwind must preserve `nn` until all resources that reference it are freed. Invalid firmware MACs are replaced with random addresses.

## Test/Build Signals
Build signals include PCI ID/device-info constants and NFP net helper availability. Runtime signals include VF driver binding, netdev creation, MSI-X allocation, queue BAR mapping without resource-size warnings, valid MAC assignment, debugfs visibility, and clean VF remove/shutdown.
