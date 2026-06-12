# Research: sources/linux/drivers/net/ethernet/sfc/falcon/efx.c

## Purpose

This is the main Falcon driver implementation. It owns module initialization, PCI probe/remove, net_device registration, interrupt/channel setup, NAPI/event processing, datapath start/stop, port/MAC/PHY lifecycle, reset/recovery handling, power management, PCI error recovery, module parameters, and shared software statistics for Solarflare SFC4000 devices.

## Important APIs/data structures

- Module parameters include `ef4_separate_tx_channels`, `rss_cpus`, `phy_flash_cfg`, IRQ adaptation thresholds, debug mask, and `interrupt_mode`.
- Exported driver entry points include `ef4_net_open()`, `ef4_net_stop()`, `ef4_realloc_channels()`, `ef4_link_status_changed()`, `ef4_link_set_advertising()`, `ef4_link_set_wanted_fc()`, `ef4_mac_reconfigure()`, `ef4_reset()`, `ef4_schedule_reset()`, IRQ moderation helpers, and `ef4_update_sw_stats()`.
- Core operation tables include `ef4_netdev_ops`, `ef4_pm_ops`, `ef4_err_handlers`, and the PCI driver `ef4_pci_driver`.
- `ef4_loopback_mode_names` and `ef4_reset_type_names` map enum values to strings used by diagnostics and self-test naming.
- Runtime state is centered on `struct ef4_nic`, `struct ef4_channel`, `struct ef4_tx_queue`, and `struct ef4_rx_queue`, with behavior delegated through `efx->type` and `efx->phy_op`.

## Control flow

Module initialization registers a netdev notifier, creates the global reset workqueue, and registers the PCI driver. PCI probe allocates a multiqueue Ethernet netdev, initializes the EF4 NIC structure and channels, maps PCI BARs, probes hardware/port/filters/channels, initializes NAPI, initializes NIC and port hardware, enables interrupts, configures netdev features, registers the netdev, and optionally probes MTD partitions.

Interface open checks disabled/special PHY state, reports current link, starts port and datapath, then starts asynchronous self-test. Interface stop calls `ef4_stop_all()`, which stops stats and monitoring, disables TX, stops the port, and flushes/finalizes datapath queues.

Event processing enters through NAPI `ef4_poll()`, which calls `ef4_process_channel()`. That drains event queues through NIC-specific logic, flushes pending RX packets, refills RX descriptors, updates BQL completion accounting, adapts RX IRQ moderation periodically, expires RFS filters, completes NAPI, and acknowledges event queue reads.

Reset flow is deferred through `ef4_schedule_reset()` and `ef4_reset_work()` when needed. `ef4_reset()` detaches the device, tears down datapath/interrupts/PHY as needed, invokes the NIC type reset, reinitializes hardware, restores filters, restarts interrupts and datapath, or disables the netdev on failure.

## Dependencies

The file depends on Linux PCI, netdevice, NAPI, ethtool, notifier, topology, interrupt, workqueue, MDIO, PM, and PCI error recovery infrastructure. Local dependencies include `net_driver.h`, `efx.h`, `nic.h`, `selftest.h`, and `workarounds.h`. The implementation delegates hardware-specific behavior to `struct ef4_nic_type` callbacks and PHY behavior to `struct ef4_phy_operations`.

## Integration points

`ef4_register_netdev()` binds `ef4_netdev_ops` and `ef4_ethtool_ops` to the kernel netdev. The PCI ID table connects SFC4000A and SFC4000B IDs to Falcon NIC type descriptors. Channel and queue setup integrates with TX/RX files, NAPI, interrupt setup, filter tables, RSS indir/key configuration, MTD support, PHY drivers, and board support objects listed in the Falcon Makefile.

## Risks

- Reset, suspend, and remove flows are highly stateful and depend on RTNL, `mac_lock`, interrupt quiescing, and work cancellation ordering.
- Channel reallocation swaps live channel arrays and rolls back on failure; resource ownership mistakes can leak or double-free event/queue resources.
- IRQ mode fallback from MSI-X to MSI to legacy changes channel topology and shared IRQ moderation semantics.
- Some hardware failures schedule broader resets; if reset recovery fails the device is intentionally disabled.
- Workqueue and notifier paths can race with unregister unless state transitions and cancellation remain ordered.

## Test/build signals

Build signals include successful compilation and linking of the `sfc-falcon` object set with this file providing module, PCI, and netdev symbols. Runtime validation includes PCI probe/remove, netdev registration and renaming, interface open/close, NAPI packet processing, TX watchdog reset scheduling, MTU change, MAC address change, RX mode changes, IRQ moderation changes, suspend/resume, PCI error recovery, and module unload. Logs from reset, link status, interrupt setup, and probe failure unwind paths are important diagnostics.
