# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/cxgb4vf_main.c

## Purpose

`cxgb4vf_main.c` is the Linux-facing control plane for the Chelsio T4/T5/T6 SR-IOV Virtual Function Ethernet driver. It owns module parameters, PCI probe/remove/shutdown, netdev operations, ethtool operations, debugfs views, adapter bring-up/teardown, queue sizing policy, interrupt selection, link/module callbacks, MAC filter management, and high-level firmware integration through VF helper calls.

## Important APIs/Data Structures

- Module state includes `DRV_DESC`, the `msi` module parameter, `DFLT_MSG_ENABLE`, `cxgb4vf_debugfs_root`, and module metadata/entry points.
- OS callbacks `t4vf_os_link_changed()` and `t4vf_os_portmod_changed()` translate firmware link/module events into carrier state and kernel log messages.
- MAC/rx-mode helpers include `cxgb4vf_set_addr_hash()`, `cxgb4vf_change_mac()`, `cxgb4vf_mac_sync()`, `cxgb4vf_mac_unsync()`, `set_rxmode()`, and `cxgb4vf_set_rxmode()`.
- Adapter lifecycle helpers include `adap_init0()`, `size_nports_qsets()`, `cfg_queues()`, `enable_msix()`, `setup_sge_queues()`, `setup_rss()`, `adapter_up()`, and `adapter_down()`.
- Netdev operations are collected in `cxgb4vf_netdev_ops`: open, stop, transmit through `t4vf_eth_xmit`, stats, RX mode, MAC address, address validation, ioctl, MTU, feature fixing, feature setting, and optional poll controller.
- Ettool operations are collected in `cxgb4vf_ethtool_ops`: link settings, FEC, driver info, message level, ring parameters, coalescing, pause parameters, link state, stats strings, physical identification, ethtool stats, register dump, and WOL reporting.
- Debugfs seq/show operations expose `mboxlog`, `sge_qinfo`, `sge_qstats`, `resources`, and `interfaces`.
- PCI integration is through `cxgb4vf_pci_probe()`, `cxgb4vf_pci_remove()`, `cxgb4vf_pci_shutdown()`, the generated Chelsio VF PCI ID table include, and `struct pci_driver cxgb4vf_driver`.

## Control Flow

Module initialization validates the `msi` parameter, creates the top-level debugfs directory, and registers the PCI driver. PCI probe then enables the device, reserves regions, sets a 64-bit DMA mask, enables bus mastering, allocates `struct adapter`, allocates a mailbox log, initializes locks/lists, maps BAR0 and optionally BAR2, waits for adapter readiness, records relaxed-ordering constraints, and calls `adap_init0()`.

`adap_init0()` performs firmware reset, reads device/VPD/SGE/RSS parameters, requires basic virtual RSS mode, initializes SGE parameters, enables encapsulated CPL support when firmware accepts it, decodes interrupt timer/counter arrays, reads VF resources, validates port and VI availability, sizes ports/queue sets, and marks firmware usable with `CXGB4VF_FW_OK`.

After early initialization, probe initializes the hash MAC list, allocates netdev/`port_info` objects for accessible ports, allocates VIs and port state when firmware is usable, optionally applies an assigned MAC ACL, chooses MSI-X or falls back to MSI, configures queue defaults, registers netdevs, creates per-adapter debugfs files, and logs the resulting VF NIC.

Opening a netdev checks firmware availability, brings the adapter up on the first opened interface, refreshes port information, starts link/VI state, reads VLAN ACL, starts TX queues, and marks the port open. `adapter_up()` performs one-time SGE queue allocation and RSS setup, requests IRQs, enables NAPI/interrupts, and starts SGE timers/processing. Stopping a netdev stops TX, drops carrier, disables the VI, clears the open bit, and tears down interrupts/NAPI when the last port closes.

Firmware event queue handling decodes CPL messages. Firmware command replies are passed to `t4vf_handle_fw_rpl()`. Egress queue updates are sanity-checked against the SGE reverse map and then wake stopped TX queues.

Remove and shutdown unregister netdevs, stop SGE, disable MSI/MSI-X, remove debugfs, free SGE resources and VIs, unmap BARs, free the mailbox log and MAC hash entries, release PCI resources, and disable the device.

## Dependencies

The file includes Linux module, PCI, DMA, netdevice, etherdevice, debugfs, ethtool, and MDIO headers. It includes `t4vf_common.h` and `t4vf_defs.h` for VF common types/helpers and includes Chelsio register/message headers for register constants and CPL formats. Within this work item, it directly depends on `adapter.h` definitions through `t4vf_common.h`, the firmware ABI constants from `t4fw_api.h`, and the build composition from the Makefile. Calls prefixed `t4vf_` are firmware/SGE helper integration points supplied by other objects in the same driver build.

## Integration Points

- Linux PCI core calls probe/remove/shutdown through `cxgb4vf_driver`.
- Linux netdev core calls `cxgb4vf_netdev_ops` and observes carrier, queue, feature, MTU, MAC, and stats changes.
- Ettool calls `cxgb4vf_ethtool_ops` to inspect link, rings, coalescing, FEC, stats, register maps, and firmware/TP versions.
- Debugfs exposes adapter mailbox, queue, resource, and interface state under the driver's debugfs root.
- Firmware helper functions provide reset, parameter discovery, VF resource discovery, VI allocation/free, port init/update, RX mode, MAC filtering, RSS configuration, statistics, LED identify, mailbox reply handling, and SGE queue allocation.
- SGE data path provides TX, RX handlers, IRQ handlers, queue allocation/free, and SGE lifecycle functions declared in `adapter.h`.

## Risks

- Probe deliberately continues in debug mode if `adap_init0()` fails, but later operations must respect `CXGB4VF_FW_OK`; missed checks could call firmware paths without a usable firmware connection.
- The global `msi` module variable is changed to `MSI_MSI` on MSI-X fallback, which can affect later sizing logic and potentially subsequent devices.
- Queue and interrupt resources are tightly coupled; partial failures in queue allocation, IRQ request, MSI-X enablement, or netdev registration must unwind in the right order.
- MAC filter fallback stores addresses in a hash list when TCAM space is exhausted; allocation failures or inconsistent list updates can desynchronize software and hardware filters.
- Debugfs mailbox dumping intentionally does not lock the mailbox log, so it can expose partially updated entries.
- Register dumping avoids the mailbox control register because reading it has side effects; future register-map changes need the same care.
- Ring parameter changes are rejected after full initialization, so admin-facing configurability depends on timing before the first open.

## Test/Build Signals

- Build signals: `CONFIG_CHELSIO_T4VF` must compile and link `cxgb4vf_main.o` with `t4vf_hw.o` and `sge.o`; unresolved `t4vf_*` symbols indicate integration breakage.
- Probe signals: successful PCI enable/resource reservation, BAR mapping, firmware readiness, VF resource discovery, MSI/MSI-X allocation, netdev registration, and debugfs creation.
- Runtime signals: `ip link set <dev> up/down`, carrier updates, RX/TX traffic through `t4vf_eth_xmit` and RX handlers, RSS distribution across configured queues, ethtool stats/register/link/FEC output, and debugfs `sge_qinfo`/`sge_qstats` consistency.
- Failure-path signals: forced firmware unavailability should leave the device in debug mode but prevent `ndo_open`; MSI-X failure should fall back to MSI if MSI can be enabled; unregister/remove/shutdown should release queues, interrupts, VIs, BAR mappings, and MAC hash entries without leaks or use-after-free.
