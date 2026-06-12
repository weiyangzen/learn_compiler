# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_main.c

## Purpose
- Implements the main Linux PCI/netdevice driver for QLogic/NetXen 1/10GbE NICs: module registration, PCI probe/remove, interrupt setup, netdevice operations, attach/detach, transmit path, NAPI poll, health monitoring, firmware reset recovery, power management, AER recovery, sysfs diagnostics, and IPv4 address offload notifications.
- Coordinates hardware helpers from `netxen_nic_hw.c` and resource/firmware/ring helpers from `netxen_nic_init.c`.

## Important APIs/Data Structures
- Module and PCI entry points: `netxen_init_module()`, `netxen_exit_module()`, `netxen_nic_probe()`, `netxen_nic_remove()`, `netxen_nic_shutdown()`, suspend/resume callbacks, and PCI error handlers.
- Netdevice operations are collected in `netxen_netdev_ops`: open, stop, xmit, stats, address validation, RX mode, MAC address, MTU, Tx timeout, and feature handling.
- Interrupt/NAPI functions include `netxen_setup_intr()`, `netxen_nic_request_irq()`, `netxen_intr()`, `netxen_msi_intr()`, `netxen_msix_intr()`, and `netxen_nic_poll()`.
- Lifecycle helpers include `netxen_start_firmware()`, `netxen_nic_attach()`, `netxen_nic_detach()`, `__netxen_nic_up()`, `__netxen_nic_down()`, and `netxen_nic_reset_context()`.
- Recovery state uses CRB device state registers, `__NX_RESETTING`, `__NX_DEV_UP`, `NETXEN_FW_RESET_OWNER`, delayed work (`fw_work`), and reference-count helpers.
- Diagnostic interfaces expose `bridged_mode`, `diag_mode`, binary `crb`, `mem`, and `dimm` sysfs entries.

## Control Flow
- Module init registers netdevice/inetaddr notifiers when IPv4 support exists, then registers the PCI driver.
- Probe enables the PCI function, requests BAR regions, allocates an Ethernet device and adapter, maps PCI resources, reads board information, validates flash firmware, starts firmware, sets port mapping and MTU limits, configures interrupts, registers the netdev, schedules firmware polling, and creates diagnostic entries.
- Open attaches firmware resources, allocates rings, requests IRQs, posts RX buffers, initializes the port, configures filters/MTU/RSS/coalescing/LRO, enables NAPI, and starts the Tx queue.
- Transmit maps the SKB and fragments for DMA, fills command descriptors, handles VLAN/checksum/TSO metadata, writes header templates for LSO when needed, advances the producer, and rings the firmware producer register.
- NAPI poll cleans Tx completions, processes RX status descriptors, completes NAPI when under budget, and re-enables interrupts when the device remains up.
- Firmware poll work checks link state when firmware link notifications are unavailable, monitors temperature and heartbeat, and schedules detach/init/attach work for reset recovery when required.
- Remove/shutdown/suspend detach the netdevice, cancel work, free rings/IRQs/DMA resources, release PCI mappings, and unregister sysfs or netdev state.

## Dependencies
- Includes Linux PCI, netdevice, interrupt, DMA, VLAN, IPv4/IPv6, sysfs, workqueue, and module infrastructure.
- Depends on `netxen_nic.h`, `netxen_nic_hw.h`, ethtool operations, firmware/image constants, register macros, ring helper functions, and exported routines from the other NetXen files.
- Uses optional `CONFIG_INET` notifier paths for IPv4 destination-address programming and optional `CONFIG_PCIEAER` for AER masking.

## Integration Points
- Calls `netxen_setup_hwops()`, board info, feature config, link/MTU, WoL, minidump, and diagnostic memory access helpers from `netxen_nic_hw.c`.
- Calls firmware and resource routines from `netxen_nic_init.c` for startup, attach, Rx/Tx processing, buffer release, and firmware reset.
- Registers with the kernel through PCI core, netdevice core, NAPI, IRQ subsystem, sysfs, PM, AER, and notifier chains.
- Exposes normal networking through `register_netdev()` and driver diagnostics through device sysfs.

## Risks
- Probe and error-unwind paths are long and resource-heavy; ordering mistakes can leak mappings, IRQs, firmware references, or netdev state.
- Firmware reset recovery coordinates delayed work, RTNL, device reference counts, and hardware state registers; races can leave the device detached or resetting.
- Tx path relies on descriptor accounting and DMA unwind correctness; fragment coalescing and LSO header copying are high-risk packet-format paths.
- Sysfs diagnostic `crb` and `mem` entries intentionally allow register and memory access when `diag_mode` is enabled, so validation must remain strict.
- Interrupt mode must be consistent across functions; the code rejects mixed MSI/MSI-X and INTx coexistence.
- IPv4 notifier handling must account for VLANs and bonding masters/slaves without duplicating stale offloaded IP entries.

## Test/Build Signals
- Build signals include successful compilation with `CONFIG_INET`, `CONFIG_PCIEAER`, PM, MSI/MSI-X, and P2/P3 revision paths.
- Runtime success signals include probe logs for memory map, firmware version, interrupt mode, registered netdev, open/close success, packet Tx/Rx counters, carrier transitions, and periodic health polling without reset loops.
- Recovery tests should cover Tx timeout, firmware heartbeat hang, AER slot reset, suspend/resume, shutdown with WoL, and sysfs diag read/write validation.
