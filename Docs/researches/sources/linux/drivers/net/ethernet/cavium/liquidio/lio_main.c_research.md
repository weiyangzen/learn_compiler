# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_main.c

## Purpose

`lio_main.c` is the primary LiquidIO PF NIC driver implementation. It registers the PCI driver and module, probes/removes Octeon devices, initializes firmware and queues, creates netdevices, implements `net_device_ops`, handles Tx and Rx control flows, manages PTP hardware timestamping, exposes SR-IOV and devlink operations, starts/stops NIC interfaces, tracks link state, and performs teardown across the Octeon device state machine.

## Important APIs and Data Structures

- Module parameters include `ddr_timeout`, `debug`, `fw_type`, and `console_bitmask`. These control firmware boot wait behavior, netif logging, firmware image selection, and debug console forwarding.
- `struct handshake` coordinates module init with asynchronous PCI probe and firmware starter work. Each Octeon device has `init` and `started` completions plus success flags.
- `struct octeon_device` is the central device object. This file sets PCI data, chip id, firmware state, status state, app mode, queues, netdev properties, SR-IOV state, devlink, watchdog task, PTP capability, and pause settings.
- `struct lio` is the private data for each Linux netdev. It stores interface index, link info, queue mappings, capabilities, workqueues, PTP clock state, link-change count, and backpointers to Octeon state.
- `union tx_info`, `struct octnet_buf_free_info`, `struct octnic_data_pkt`, `union octnic_cmd_setup`, and Octeon command descriptors form the Tx command path.
- `struct net_device_ops lionetdevops` binds Linux netdev callbacks to LiquidIO operations: open, stop, xmit, stats, MAC, multicast, VLAN, MTU, features, SR-IOV VF configuration, port parent id, and hardware timestamp get/set.
- `struct devlink_ops liquidio_devlink_ops` exposes eswitch mode get/set for switchdev-capable firmware.

## Control Flow

Module load starts in `liquidio_init()`. It initializes the global Octeon device list, registers the PCI driver, waits briefly for the first probe, waits for all probed devices to complete `octeon_device_init()`, and then waits up to 30 seconds for firmware/NIC startup through the `started` completion. `liquidio_exit()` unregisters the PCI driver.

PCI probe in `liquidio_probe()` allocates an Octeon device, enables MSI-X by default for CN23XX PF, sets PTP capability for CN66XX/CN68XX, stores PCI and subsystem ids, initializes handshake completions, calls `octeon_device_init()`, starts a CN23XX PF watchdog thread on the first PF of an adapter, and initializes default pause state. Removal stops the watchdog, tears down switchdev representor module state if needed, stops NIC netdevices, destroys Octeon resources, and frees device memory.

`octeon_device_init()` performs staged hardware initialization. It enables PCI and DMA, runs chip-specific setup and BAR mapping, registers the device, decides whether firmware is preloaded or must be loaded, initializes dispatch handlers, schedules `nic_starter`, turns IO queues off, sets up device registers, soft-command pool, instruction queues, response list, output queues, CN23XX mailbox and IOQ vectors, tasklet, interrupts, credits output queues, enables IO queues, optionally waits for DDR/bootloader, initializes consoles, downloads firmware, completes the init handshake, and leaves the device in `OCT_DEV_HOST_OK`.

`nic_starter()` polls until firmware reports `OCT_DEV_CORE_OK`. It then moves to `OCT_DEV_RUNNING`, calls `liquidio_init_nic_module()` for NIC firmware, sets the started handshake flag on success, and completes the startup handshake.

`setup_nic_devices()` creates netdevices after firmware is ready. It registers dispatch and request-free callbacks, sends `OPCODE_NIC_IF_CFG` soft commands to retrieve interface queue masks, firmware version, MAC, link info, and capabilities, allocates `alloc_etherdev_mq()` netdevices, sets real queue counts, fills `lio->linfo`, configures features and VLAN capabilities, assigns random VF MACs, sets the PF MAC, creates IO queues with `liquidio_setup_io_queues()`, allocates gather lists, installs ethtool ops, enables default firmware features, creates link/time/Rx OOM workqueues, registers the netdev, enables checksum offloads, initializes speed/FEC state, and finally creates/registers a devlink instance.

Opening an interface through `liquidio_open()` disables the DROQ tasklet and enables NAPI, opens a PTP clock if supported, sets the running flag, starts Tx queue polling when not using CN23XX PF MSI-X, starts all Tx queues, marks the interface open for link events, sends `OCTNET_CMD_RX_CTL` to enable firmware Rx forwarding, and schedules periodic stats work. `liquidio_stop()` reverses this: clear running state, stop carrier and Tx, send Rx disable, cancel polling/stats, unregister PTP, wait for clean output queues, disable NAPI, and re-enable tasklet fallback.

Transmit starts in `liquidio_xmit()`. It selects the IQ from the SKB queue mapping, rejects packets when down or link-down, stores private free information in `skb->cb`, checks queue fullness, prepares command setup flags for checksum, tunnel checksum, and timestamping, DMA maps either a linear buffer or a gather list for fragmented SKBs, adds GSO metadata, inserts VLAN priority/id into the instruction header, sends either a timestamped soft-command-backed data packet or a normal NIC data packet, stops the subqueue on `IQ_SEND_STOP`, updates Tx timestamp and software stats, and frees/unmaps on failures. Free callbacks `free_netbuf()`, `free_netsgbuf()`, and `free_netsgbuf_with_resp()` unmap DMA and recycle gather entries on completion.

Link and stats integration is event-driven. Firmware NIC info dispatch calls `lio_nic_info()`, which parses the link status response and calls `update_link_status()` for the matching GMX port. That updates `lio->linfo.link`, carrier state, Tx queues, max MTU, link-change count, and schedules MTU reduction work if firmware lowers the max MTU below the current netdev MTU. `liquidio_get_stats64()` aggregates per-IQ and per-DROQ counters plus firmware link stats into rtnl stats.

PTP support exists for CN6XXX devices. `liquidio_ptp_init()` programs the hardware clock compensation register. `oct_ptp_open()` registers a PHC per netdev. `liquidio_hwtstamp_set()` toggles Rx timestamp acceptance state, Tx timestamping is treated as always available, `send_nic_timestamp_pkt()` requests firmware Tx timestamps, and `handle_timestamp()` reports them through `skb_tstamp_tx()`.

SR-IOV and switchdev support are implemented through netdev VF callbacks, PCI SR-IOV configure, and devlink. PF callbacks set VF MAC, VLAN, spoof-check, trust, and link state via control or soft commands and read VF stats. `liquidio_enable_sriov()` enables/disables VFs and representors. Devlink eswitch mode switches between legacy and switchdev by creating or destroying VF representors when firmware advertises `LIQUIDIO_SWITCHDEV_CAP`.

Teardown is state-based in `octeon_destroy_resources()`. It walks the current Octeon status and falls through cleanup stages: stop queues, remove consoles, wait for pending requests, disable IO queues, drain output queues, complete pending IQ requests, process ordered lists, free soft-command lists, disable/free IRQs, free IOQ vectors/mailboxes, delete DROQs/IQs, disable SR-IOV, free soft-command pool, delete dispatch list, cancel starter work, deregister/reset device, unmap BARs, disable PCI, and kill the DROQ tasklet.

## Dependencies

- Linux kernel subsystems: PCI driver core, PCI AER, MSI/MSI-X, firmware loader, netdevice core, NAPI, SKB/DMA APIs, VLAN and UDP tunnel offload APIs, PTP clock APIs, devlink, SR-IOV, workqueues, tasklets, kthreads, completions, module refs, and rtnetlink-managed netdev configuration.
- LiquidIO lower layers from included headers: Octeon queue management, response manager, firmware/console helpers, CN66XX/CN68XX/CN23XX setup functions, mailbox/SR-IOV helpers, VF representor support, firmware image names, control packet and soft-command formats, chip config macros, and register access helpers.
- `lio_core.c` provides queue setup, gather-list management, common firmware feature commands, Rx OOM work setup, MTU changes, stats polling, speed/FEC helpers, interrupt setup, and clean-OQ wait helpers.
- `lio_ethtool.c` installs ethtool operations after netdevice allocation.

## Integration Points

- The PCI driver table binds Cavium 68xx, 66xx, and 23xx PF device ids to `liquidio_probe()` and `liquidio_remove()`.
- Firmware startup is coordinated through Octeon dispatch callbacks: `OPCODE_NIC_CORE_DRV_ACTIVE` handled by lower code, `OPCODE_NIC_VF_DRV_NOTICE` handled in this file, and `OPCODE_NIC_INFO` handled by `lio_nic_info()`.
- The Linux networking stack enters through `lionetdevops`, while ethtool enters through operations set by `liquidio_set_ethtool_ops()`.
- Queue setup and data path are split: this file owns netdev lifecycle and Tx, while `lio_core.c` owns DROQ/NAPI Rx delivery and interrupt setup.
- VF representor support integrates with `lio_vf_rep_*()` functions and devlink eswitch mode, gated by firmware capabilities.
- Hardware timestamping integrates both netdev hwtstamp callbacks and ethtool timestamp-info support in `lio_ethtool.c`.

## Risks

- Initialization is asynchronous and stateful. Probe, module init, firmware boot, and starter work communicate through global handshakes; missed completions or partial failures can block module init or trigger broad cleanup.
- `octeon_destroy_resources()` relies on correct `oct->status` staging and fallthrough cleanup. A status set too early or too late can skip needed cleanup or free resources that were never initialized.
- Tx error paths must unmap exactly what was mapped. Fragmented SKBs use recycled gather lists; DMA mapping failures after some fragments are mapped must return the gather entry and unmap prior fragments correctly.
- `skb->cb` is used for driver-private Tx completion metadata. Any competing use before completion would corrupt DMA unmap/free state.
- Feature, VF, VLAN, checksum, queue, and Rx control commands are firmware-dependent. Some paths log errors but keep local state changes minimal, so host and firmware state can diverge after command failures.
- Version checks based on string comparison appear in SR-IOV trust and ethtool queue handling; version formats with multi-digit components could compare incorrectly.
- Watchdog behavior marks cores crashed, disables VF links on both PFs in the same slot, and manipulates module references for loaded VFs. Incorrect VF masks or paired-device detection can affect module unload and VF availability.
- Workqueues for Tx polling, link status, time sync, Rx OOM, and stats all reference `struct lio`; teardown must cancel them before freeing netdev memory.

## Test and Build Signals

- Build should cover module init/exit, PCI probe/remove, `CONFIG_PCI_IOV`, PTP timestamping, devlink, and UDP tunnel offload paths where the kernel config enables them.
- Probe signals include successful PCI enablement, BAR mapping, queue setup, interrupt setup, firmware load or preloaded firmware detection, `OCT_DEV_HOST_OK`, starter completion, netdev registration, and devlink registration.
- Netdev smoke tests should include `ip link set <dev> up/down`, carrier changes from firmware, ping or throughput traffic, MTU changes, MAC changes, multicast/promiscuous toggles, VLAN filter add/delete, and feature toggles for LRO/Rx checksum/VLAN filter.
- Tx/Rx tests should exercise linear SKBs, fragmented SKBs, TSO/TSO6, hardware VLAN tag insertion, VxLAN UDP tunnel offload, checksum offload, queue full/backpressure, and Tx timeout recovery.
- PTP tests on CN6XXX should validate PHC registration, `SIOCSHWTSTAMP`/netlink hwtstamp configuration, Rx timestamp delivery, and Tx timestamp callbacks.
- SR-IOV tests should enable/disable VFs, set VF MAC/VLAN/spoof-check/trust/link-state, load/unload VF drivers, collect VF stats, and switch devlink eswitch mode when firmware supports switchdev.
- Teardown tests should remove the module or unbind the PCI device after traffic and with VFs configured, checking for leaked IRQs, pending work warnings, DMA mapping warnings, and stale netdev/devlink objects.
