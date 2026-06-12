# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx.c

## Purpose
`efx.c` is the Siena driver's main module and PCI/netdevice integration file. It owns module parameters, PCI probe/remove, netdevice operations, port and NIC probing, interrupt moderation defaults, XDP attach/xmit hooks, suspend/resume, SR-IOV entry points, and module init/exit.

## Important APIs/data structures
The file defines module parameters for interrupt mode, RSS CPU count, separate TX channels, PHY flash mode, and debug message level. It registers `efx_netdev_ops`, `efx_siena_ethtool_ops`, `efx_pci_driver`, and the PCI ID table for SFC9020/SFL9021 Siena devices.

Important entry points include `efx_pci_probe()`, `efx_pci_remove()`, `efx_net_open()`, `efx_net_stop()`, `efx_siena_usecs_to_ticks()`, `efx_siena_init_irq_moderation()`, `efx_siena_get_irq_moderation()`, `efx_siena_update_sw_stats()`, XDP handlers, and module `efx_init_module()`/`efx_exit_module()`.

The main state object is `struct efx_nic`, allocated as netdev private data. It is configured through the `struct efx_nic_type` callback table carried in PCI `driver_data`.

## Control flow
Module initialization registers a netdevice notifier, optionally initializes SR-IOV support, creates the reset workqueue, and registers the PCI driver. PCI probe allocates an Ethernet netdevice, initializes `struct efx_nic`, maps PCI I/O, probes NIC/port/filters/channels, initializes NAPI, hardware, port, interrupts, netdev features, and registers the netdevice. Probe retries the post-I/O initialization path on early failures caused by scheduled resets.

Opening the netdevice checks disabled/special states, handles possible MC reboot reset, reports link state, starts the full datapath, detaches if reset-disabled, and starts async self-test. Stopping calls `efx_siena_stop_all()`.

Removal closes the device, disables interrupts, tears down SR-IOV, unregisters netdev/sysfs/MTD, finalizes NAPI, interrupt state, port/NIC state, I/O mappings, and structure allocation. Power management freezes the datapath, powers off PCI, restores power, resets hardware, reinitializes the NIC, and thaws operation.

## Dependencies
This file includes and depends on Siena-local `net_driver.h`, `efx.h`, `efx_common.h`, `efx_channels.h`, TX/RX common helpers, `nic.h`, `io.h`, `selftest.h`, `sriov.h`, `mcdi_port_common.h`, `mcdi_pcol.h`, and `workarounds.h`, plus Linux PCI, netdevice, notifier, ethtool, interrupt, and XDP/BPF APIs.

## Integration points
`efx.c` wires the Siena driver to the kernel through PCI, netdevice operations, ethtool operations, PM callbacks, PCI error handlers from `efx_common.c`, and optional SR-IOV. It calls channel allocation/probe/start functions from `efx_channels.c` and lifecycle/reset helpers from `efx_common.c`.

## Risks
Probe/remove ordering is delicate: interrupts, NAPI, filters, port state, and hardware callbacks must be initialized and unwound in reverse order. `efx->state` and `reset_pending` gate reset scheduling and netdevice attachment; races here can leave devices detached or disabled. XDP setup enforces MTU limits and previous RX queue info success. Interrupt moderation values must respect hardware timer limits and shared RX/TX channel constraints.

## Test/build signals
Build signals include successful linking of the `sfc-siena` module with all callback symbols resolved. Runtime signals include PCI probe logs, netdevice registration, `ip link set up/down`, interrupt mode selection, ethtool coalesce behavior, XDP program attach/xmit, suspend/resume, hotplug remove, and module load/unload.
