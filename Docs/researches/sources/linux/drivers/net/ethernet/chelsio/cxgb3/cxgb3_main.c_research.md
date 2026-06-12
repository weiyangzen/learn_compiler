# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_main.c

## Purpose

This file is the main Linux PCI/netdev driver for Chelsio T3 `cxgb3` Ethernet adapters. It owns PCI probe/remove, net_device creation and operations, adapter bring-up/shutdown, interrupt selection, SGE queue setup, firmware/TP SRAM updates, link/MAC/PHY handling, offload open/close integration, ethtool/sysfs/ioctl controls, periodic health checks, and PCI/fatal-error recovery.

## Important APIs and Data Structures

- Module parameters `dflt_msg_enable`, `msi`, and `ofld_disable` control logging, interrupt mode selection, and default offload activation.
- `cxgb3_pci_tbl[]` lists supported Chelsio PCI device IDs and adapter-info indices.
- Global `cxgb3_wq` is a private workqueue used to avoid rtnl/linkwatch deadlocks for link, fatal-error, doorbell, and periodic tasks.
- Adapter lifecycle functions include `init_one()`, `remove_one()`, `cxgb3_init_module()`, and `cxgb3_cleanup_module()`.
- Runtime bring-up/shutdown centers on `cxgb_up()`, `cxgb_down()`, `cxgb_open()`, `__cxgb_close()`, `cxgb_close()`, `offload_open()`, and `offload_close()`.
- Hardware setup helpers include `setup_sge_qsets()`, `setup_rss()`, `init_napi()`, `init_tp_parity()`, `bind_qsets()`, `init_smt()`, `init_port_mtus()`, `upgrade_fw()`, and `update_tpsram()`.
- User control surfaces include `cxgb_ethtool_ops`, `cxgb_netdev_ops`, `cxgb_siocdevprivate()`, sysfs groups `cxgb3_attr_group` and `offload_attr_group`, and traffic-manager `sched0` through `sched7` attributes.
- Recovery/work functions include `t3_adap_check_task()`, `ext_intr_task()`, `fatal_error_task()`, `t3_fatal_err()`, `t3_io_error_detected()`, `t3_io_slot_reset()`, and `t3_io_resume()`.

## Control Flow

Module load calls `cxgb3_offload_init()` and registers the PCI driver. Probe (`init_one()`) creates the private workqueue if needed, enables PCI and DMA, maps BAR0 registers, allocates one `net_device` per port, initializes adapter locks/work items, prepares hardware with `t3_prep_adapter()`, registers available netdevs, initializes iSCSI MACs, turns on LEDs, registers offload device state if supported, chooses MSI-X/MSI/legacy interrupts, sets queue-set counts, creates sysfs attributes, and prints port information.

Opening the first port calls `cxgb_up()`, which performs one-time firmware/TP checks and upgrades, clears interrupts, initializes hardware, configures ULP/TP parameters, allocates SGE queue sets, configures VLAN mode and RSS, initializes NAPI, starts timers, requests IRQs, enables NAPI/SGE/interrupts, initializes TP parity when applicable, and binds queue sets to packet schedulers. `cxgb_open()` then marks the port open, optionally calls `offload_open()`, configures real queue counts, starts link/MAC/PHY, enables port interrupts, starts TX queues, schedules periodic checks, and notifies offload clients.

Close reverses per-port state: interrupts and queues stop, PHY powers down, carrier drops, MAC disables, open bits are cleared, periodic checks are cancelled when the last port closes, and `cxgb_down()` stops SGE/interrupts/NAPI/IRQs when no device remains open. Offload close removes clients, sysfs offload attributes, deferred TID work, dummy ops, TP offload mode, and offload data.

Probe removal unregisters netdevs, stops SGE/timers, unregisters offload device state, disables MSI/MSI-X, frees netdevs and buffers, unmaps MMIO, releases regions, and disables PCI. Fatal errors and PCI EEH paths close/offload-stop ports, reset or reenable hardware, replay adapter preparation, and resume ports under rtnl locking.

## Dependencies

The file depends heavily on Linux PCI, DMA, netdevice, ethtool, MDIO, VLAN, firmware loader, workqueue, rtnl, NAPI, sysfs/device attributes, uaccess, and PCI error recovery APIs. Local dependencies include `common.h`, `cxgb3_ioctl.h`, `regs.h`, `cxgb3_offload.h`, `version.h`, `cxgb3_ctl_defs.h`, `t3_cpl.h`, and `firmware_exports.h`. It calls many lower-level T3 helpers for SGE, TP, MAC, PHY, MC7, firmware, EEPROM, interrupts, and adapter preparation.

## Integration Points

- The Linux PCI core enters through `struct pci_driver driver`; the networking stack enters through `struct net_device_ops cxgb_netdev_ops`.
- Ethtool operations expose statistics, ring/coalesce settings, EEPROM access, register dumps, link settings, pause settings, and physical identification.
- Private `SIOCCHIOCTL` commands expose qset tuning, firmware load, MTU table, PM page config, memory reads, and trace filter programming.
- Offload integration uses `cxgb3_adapter_ofld()`, `offload_open()`, `offload_close()`, `cxgb3_event_notify()`, and `cxgb3_offload_activate()/deactivate()` from the offload layer.
- Firmware assets declared with `MODULE_FIRMWARE()` are requested for T3 firmware, TP SRAM, and EDC images.
- `regs.h` supplies all hardware offsets/fields used for interrupt, MAC, TP, SGE, and diagnostic register operations.

## Risks

- Bring-up has many partial-failure exits; IRQs, NAPI, SGE resources, offload state, sysfs attributes, and registered netdevs must be unwound in the right order.
- The first-open/last-close model depends on `open_device_map` bits, including `OFFLOAD_DEVMAP_BIT`; incorrect bit handling can leave hardware running or shut it down while a port/offload user is active.
- Firmware and TP SRAM upgrade paths run during first bring-up and depend on firmware files, checksums, version macros, and hardware compatibility.
- Some settings are locked out after `FULL_INIT_DONE`; user-space tools must configure qsets, PM, filters, servers, and rings before first activation.
- Workqueue tasks interact with rtnl, linkwatch, interrupts, and reset recovery; ordering mistakes can deadlock or race with netdev close.
- Direct user ioctls read and write hardware memory/register-related state; capability checks and bounds validation are critical.

## Test and Build Signals

Build signals include successful module compilation with PCI, netdev, ethtool, firmware, VLAN, MDIO, and optional netpoll support. Runtime signals include PCI probe registering at least one netdev, successful first `ip link set up`, correct interrupt mode selection, NAPI/SGE queue operation, firmware/TP version checks or upgrades, link up/down notifications, ethtool stats/register/EEPROM operations, private qset/ioctl validation, offload client notifications when enabled, clean close/remove, and fatal/PCI error recovery that restores previously running ports.
