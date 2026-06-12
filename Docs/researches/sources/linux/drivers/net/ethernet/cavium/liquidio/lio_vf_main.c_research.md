# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_vf_main.c

## Purpose
`lio_vf_main.c` is the PCI and netdev entry point for the Cavium LiquidIO virtual-function driver. It binds CN23xx VF PCI devices, initializes the Octeon VF hardware abstraction, completes PF/VF handshake, creates the VF network interface, and implements VF transmit, open/stop, feature, VLAN, multicast, timestamp, and cleanup paths.

## Important APIs/Data Structures
- `liquidio_vf_pci_driver`, `liquidio_vf_pci_tbl`, and `liquidio_vf_err_handler` register the Linux PCI driver and AER callback.
- `lionetdevops` wires the netdev operations: open/stop, xmit, stats, MAC, rx mode, VLAN filter, MTU, feature negotiation, and hardware timestamp get/set.
- `struct oct_timestamp_resp` and `union tx_info` carry timestamp response and GSO metadata inside soft/PCI commands.
- `liquidio_xmit()` builds `struct octnic_data_pkt`, maps SKB data or SG fragments, sets checksum/VLAN/GSO/timestamp fields, and submits via `octnet_send_nic_data_pkt()` or `send_nic_timestamp_pkt()`.
- `setup_nic_devices()` consumes `OPCODE_NIC_IF_CFG` firmware responses, allocates `struct net_device`, initializes `struct lio`, queue mappings, features, NAPI/Rx OOM work, ethtool hooks, and registers the interface.

## Control Flow
Module load calls `liquidio_vf_init()`, initializes the global Octeon device list, and registers the PCI driver. Probe allocates an `octeon_device`, attaches it to `pci_dev`, sets CN23xx VF identity, and delegates to `octeon_device_init()`.

`octeon_device_init()` advances `oct->status` through PCI enablement, CN23xx VF register setup, dispatch setup, queue-off state, device register setup, soft-command pool, instruction queues, response lists, output queues, mailbox, MSI-X vectors, interrupts, PF/VF handshake, IO queue enablement, OQ credit posting, and finally NIC module initialization. `liquidio_init_nic_module()` sets one VF port and calls `setup_nic_devices()`.

Runtime receive link-status events enter through a dispatch registration for `OPCODE_NIC_INFO` and call `lio_nic_info()`, which validates the response length, extracts `union oct_link_status`, byte-swaps it, and updates the matching netdev via `update_link_status()`. Open enables NAPI and Rx forwarding; stop sends firmware Rx control off, disables carrier/queues, drains OQ descriptors, disables NAPI, and cancels stat polling.

Teardown starts in `liquidio_vf_remove()`: it stops NIC interfaces if the NIC app is active, then `octeon_destroy_resources()` unwinds resources based on the last reached `oct->status`. The unwind path disables IO/interrupts, flushes pending requests, frees MSI-X vectors, asks for FLR where needed, deletes DROQs/IQs/response lists/dispatch state, unmaps BARs, disables PCI, and kills the DROQ tasklet.

## Dependencies
- Linux PCI, interrupt, netdev, VLAN, UDP tunnel, timestamp, DMA, NAPI, and workqueue APIs.
- LiquidIO shared contracts from `liquidio_common.h`, `octeon_device.h`, `octeon_droq.h`, `octeon_iq.h`, `response_manager.h`, `octeon_nic.h`, `octeon_main.h`, `octeon_network.h`, and `cn23xx_vf_device.h`.
- Lower-level helpers for soft commands, IQ/DROQ setup, response lists, queue doorbells, PF/VF mailbox, interrupt setup, Rx OOM work, gather lists, and ethtool hooks.

## Integration Points
- PCI core invokes probe/remove and AER error handling.
- Netdev core invokes `lionetdevops`; UDP tunnel core uses `liquidio_udp_tunnels`.
- Firmware control plane uses `OPCODE_NIC_CMD`, `OPCODE_NIC_IF_CFG`, `OPCODE_NIC_INFO`, and timestamp response opcodes over Octeon soft/data commands.
- `octeon_device.c` supplies device allocation, dispatch list, queue setup, CSR helpers, and state strings.
- `octeon_droq.c` delivers slow-path firmware messages to `lio_nic_info()` through the dispatch table.

## Risks
- Error handling after partial setup depends on accurate `oct->status`; missing a state transition can leak or double free resources.
- TX SG DMA mapping failure paths return `NETDEV_TX_BUSY` after some mappings and gather-list state may already be touched; changes here must preserve unmap and list restoration.
- `setup_nic_devices()` assumes soft-command allocation succeeds before dereferencing `sc`; hardening would require a null check if behavior is changed.
- VF initialization is tightly ordered around PF/VF handshake and interrupt re-enable; reordering can break OQ tick/coalescing values.
- Many firmware ABI fields are bitfields and endian-sensitive; compiler/layout changes must be validated against firmware expectations.

## Test/Build Signals
- Build coverage should include the LiquidIO VF object with `CONFIG_LIQUIDIO_VF` or the equivalent kernel config enabling this source.
- Useful runtime signals are PCI probe logs, PF/VF handshake success, `OCTEON_CN23XX VF: <n> ioqs`, netdev registration, link status updates, and successful open/stop.
- Exercise TX with linear SKBs, SG SKBs, VLAN tags, TSO/GSO, checksum offload, VXLAN port programming, and TX timestamp requests.
- Teardown tests should cover interface down, module unload, PCI remove, and AER fatal/nonfatal paths to confirm the state-machine cleanup.
