# Research: sources/linux/drivers/net/ethernet/sfc/ef100_netdev.c

## Purpose
`ef100_netdev.c` owns EF100 netdevice creation, registration, open/stop, transmit entry points, notifier hooks, and teardown. It bridges the PCI/NIC probe layer to Linux networking and the shared SFC channel/filter/interrupt/datapath infrastructure.

## Important APIs and Data Structures
- `ef100_probe_netdev()` allocates and initializes `struct net_device`, probes PHY/channels/filters, configures RSS and MAC address, registers devlink and the netdevice, and initializes PF-specific TC/MAE/SR-IOV support.
- `ef100_remove_netdev()` closes and unregisters the netdevice, unregisters notifiers, disables SR-IOV if needed, removes filters/channels/devlink/TC state, and frees the netdevice.
- `ef100_net_open()` allocates interrupts, channels, and VIs, remaps BAR space, starts NAPI, filters, interrupts, stats, datapath queues, link polling, and representors.
- `ef100_net_stop()` performs the reverse shutdown path for a running netdevice.
- `__ef100_hard_start_xmit()` is shared by the PF netdevice and EF100 representors; it accepts an optional `struct efx_rep *`.
- `ef100_netdev_event()` and `ef100_netevent_event()` forward netdev/netevent notifications to TC code when MAE privileges exist.

## Control Flow
Probe returns early when firmware marks the PCI function as having no active network port. Otherwise it allocates an Ethernet netdevice, stores the probe pointer in private data, sets feature masks, applies TSO limits from `struct ef100_nic_data`, initializes datapath capabilities, probes PHY and channel structures, creates the filter table, seeds RSS, obtains the MAC address, registers devlink, registers the netdevice, performs PF-only MAE/representor/TC setup, and registers netdevice and netevent notifiers.

Open updates the device name, checks disabled state, probes interrupts, sets channels, frees stale VIs, allocates enough VIs for TX/RX/XDP, retries with fewer channels if firmware returns fewer VIs than requested, probes channels, remaps BAR memory for allocated VIs, initializes NAPI, filters, interrupts, MAC stats, starts all datapath queues, polls link state, marks the state up, and attaches representors.

Stop detaches representors, stops the netdev queue and datapath, finalizes stats/interrupts/filters/NAPI/channels/VIs, removes interrupts, and marks the device down. Transmit maps the SKB queue to a TX channel, selects queue 0 in that channel, and delegates enqueueing to EF100 TX code; errors are converted into drops while returning `NETDEV_TX_OK`.

## Dependencies
This file includes the EF100 headers `ef100_netdev.h`, `ef100_ethtool.h`, `ef100_nic.h`, and `ef100_regs.h`, plus shared SFC channel, common, TX, RX, filter, TC, devlink, and MCDI headers. It depends on `ef100_nic.c` for NIC data, capabilities, MAC lookup, PF setup, and filter table probing, and on `ef100_rep.c` through the `struct efx_rep` transmit path declared in `ef100_netdev.h`.

## Integration Points
`ef100.c` calls `ef100_probe_netdev()` after successful PCI/NIC probe and `ef100_remove_netdev()` during PCI removal. `ef100_ethtool_ops` is installed here. `ef100_probe_netdev_pf()` from `ef100_nic.c` is called for PF-only MAE/TC/representor setup. Representor attach/detach hooks are invoked on netdev open/stop. TC notifier forwarding is gated by `nic_data->grp_mae`.

## Risks
- The open failure path calls `ef100_net_stop()` even after partial setup; that stop path must tolerate resources that were not initialized.
- VI allocation retry changes `efx->max_channels` and reprobes interrupts/channels; off-by-one or stale state bugs can cause missing queues or interrupt mismatches.
- BAR remapping after channel probe changes `efx->membase`; consumers must not retain stale MMIO pointers.
- Probe failure after devlink lock acquisition relies on `efx_probe_devlink_unlock()` and later remove paths to handle partially created devlink/netdev state.
- Transmit always returns `NETDEV_TX_OK`, so drop accounting is the primary signal of enqueue failures.

## Test and Build Signals
Runtime validation includes successful `register_netdevice()`, `ip link set up/down`, transmit and drop counters, VI allocation retry behavior, interrupt/NAPI bring-up, filter table insertion/removal, MAC stats start/stop, link polling after open, notifier registration/unregistration, PF representor attach/detach, and clean probe failure unwinds. Build coverage should include SR-IOV/TC-enabled and disabled configurations.
