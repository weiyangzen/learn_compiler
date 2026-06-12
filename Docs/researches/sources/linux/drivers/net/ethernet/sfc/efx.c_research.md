# Research: sources/linux/drivers/net/ethernet/sfc/efx.c

## Purpose
Provides the main SFC PCI/netdev driver lifecycle: module parameters, port/NIC probe and removal orchestration, netdev operations, stats, XDP hooks, PCI probe/remove, SR-IOV configure dispatch, power management, shutdown, and module init/exit.

## Important APIs/Data Structures
- Module parameters include `efx_separate_tx_channels`, interrupt moderation defaults, `phy_flash_cfg`, and debug flags.
- `efx_net_open()` and `efx_net_stop()` implement netdev up/down.
- `efx_netdev_ops` wires open/stop, transmit, MAC/MTU/features, VLAN, SR-IOV VF controls, XDP, timestamping, and physical port IDs.
- `efx_stat_ops` exposes queue and base netdev statistics.
- PCI hooks include `efx_pci_probe()`, `efx_pci_remove()`, `efx_pci_shutdown()`, PM callbacks, and the `efx_pci_driver`.
- XDP entry points include `efx_xdp_setup_prog()`, `efx_xdp()`, and `efx_xdp_xmit()`.

## Control Flow
PCI probe allocates and initializes `struct efx_nic`, sets NIC type data, initializes I/O, probes devlink, NIC, interrupts, channels, port, MTD, and netdev registration in staged functions with cleanup labels. Netdev open checks disabled state, attaches the device, enables interrupts, starts all datapath/port activity, and enables UDP tunnel updates. Stop detaches, stops all queues/datapath, disables interrupts, and clears tunnel callbacks. Remove unregisters the netdev, tears down hardware resources, devlink, MTD, channels, interrupts, and common structures. PM freeze/suspend/restore paths detach and reset/reinitialize around PCI power state changes.

## Dependencies
- Common machinery from `efx_common.h`, channels from `efx_channels.h`, RX/TX helpers, NIC type callbacks, MCDI port protocol, SR-IOV, devlink, selftest, and workarounds.
- Kernel PCI, netdevice, notifier, ethtool, XDP/BPF, and UDP tunnel facilities.

## Integration Points
- Registers the SFC PCI driver and netdev with kernel PCI/networking subsystems.
- Dispatches NIC-generation-specific operations through `efx->type`.
- Bridges netdev operations to shared implementations in `efx_common.c`, `efx_channels.c`, `ethtool.c`, and EF100/EF10-specific files.
- Calls EF100 or EF10 SR-IOV configure functions through NIC-type hooks.

## Risks
- Probe/remove and PM paths have many ordered stages; incorrect cleanup order can leak IRQs, channels, devlink instances, or netdev state.
- XDP program changes require MTU and RX buffer constraints to stay synchronized with datapath allocation.
- Device association lists and notifier handling must avoid stale names and primary/secondary NIC links.
- Reset or suspend while netdev is active must coordinate RTNL, device detach, interrupts, and datapath stop/start ordering.

## Test/Build Signals
- Build coverage includes PCI IDs, module init/exit, netdev ops, and PM callbacks.
- Runtime smoke tests include PCI probe/remove, `ip link set up/down`, transmit/receive, stats, XDP attach/detach, suspend/resume, SR-IOV configure, and shutdown.
