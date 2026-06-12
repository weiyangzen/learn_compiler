# Research: sources/linux/drivers/s390/net/qeth_l2_main.c

## Purpose
This file implements the qeth layer 2 discipline. It handles L2 MAC and VLAN programming, L2 transmit header preparation, netdevice operation tables, bridge and switchdev integration, bridgeport commands and notifications, VNIC characteristics, online/offline transitions, and the exported `qeth_l2_discipline`.

## Important APIs/Data Structures
- `qeth_l2_discipline` provides the discipline callbacks: setup, remove, set online, set offline, and control-event handling.
- Netdevice operation tables `qeth_l2_iqd_netdev_ops` and `qeth_l2_osa_netdev_ops` connect qeth L2 to Linux networking.
- `struct qeth_mac` entries stored in `card->rx_mode_addrs` cache MAC address add/delete state.
- Bridge event work structures and switchdev notifier state coordinate bridge FDB synchronization.
- Bridgeport helpers include `qeth_bridgeport_query_ports()`, `qeth_bridgeport_setrole()`, and `qeth_bridgeport_an_set()`.
- VNIC helpers include `qeth_l2_vnicc_set_state()`, `qeth_l2_vnicc_get_state()`, `qeth_l2_vnicc_set_timeout()`, and `qeth_l2_vnicc_get_timeout()`.

## Control Flow
MAC and VLAN operations allocate IPA commands, fill L2 command payloads, submit them through `qeth_send_ipa_cmd()`, and translate adapter return codes into Linux errno values. Transmit uses `qeth_l2_hard_start_xmit()` to select an output queue and `qeth_l2_fill_header()` to fill L2 or L2 TSO qeth headers with cast type, checksum, length, and VLAN metadata. Receive-mode changes are deferred to `qeth_l2_rx_mode_work()`, which reconciles cached MAC entries with hardware.

Bridge integration runs in both directions. Device-to-bridge notifications emit uevents or switchdev/FDB updates when hardware reports address changes. Bridge-to-device updates are queued as work, then converted into PNSO address programming or FDB notifications. Bridgeport commands build SETBRIDGEPORT IPA commands, query support and local role/state, set primary/secondary/none roles, and enable or disable address notifications. VNIC initialization queries supported characteristics and commands, restores user-requested defaults, and applies timeout/state changes when hardware is reachable.

Online setup detects bridge/FDB support, queries bridgeport support, registers the device MAC, initializes VNIC characteristics, moves the card to `CARD_STATE_SOFTSETUP`, enables qeth threads, registers or reattaches the netdevice, and schedules NAPI if needed. Offline setup disables threads, drains receive-mode cache, clears PNSO mode, flushes bridge FDB state when needed, and returns the card to down state.

## Dependencies
The file depends on qeth core command allocation/submission, QDIO queue helpers, card predicates, IPA command structures, NAPI, netdevice APIs, VLAN APIs, switchdev, bridge attributes, CHSC/PNSO data structures, and kernel workqueue/notifier primitives. It uses declarations from `qeth_l2.h` for sysfs-visible bridgeport and VNIC functions.

## Integration Points
The exported `qeth_l2_discipline` is consumed by the qeth core discipline manager. Netdevice operations integrate with `qeth_open()`, `qeth_stop()`, `qeth_xmit()`, stats, feature handling, VLAN add/remove callbacks, and ioctl handling. Switchdev notifier registration integrates with the Linux bridge, while bridgeport and address-change IPA control events enter through `qeth_l2_control_event()`. L2 sysfs calls into bridgeport and VNIC APIs declared by `qeth_l2.h`.

## Risks
Bridgeport, VNIC characteristics, and bridge learning synchronization are mutually constrained; enabling the wrong combination can leave hardware and Linux bridge state inconsistent. Many operations depend on card reachability, so offline cached settings must be correctly replayed during online recovery. MAC/VLAN programming return-code translation affects user-visible errors. Workqueue paths and notifier refcounts need correct lifetime handling during device removal. Transmit header changes are high risk because incorrect cast, VLAN, checksum, or TSO fields affect packet delivery.

## Test/Build Signals
Build signals include successful module compilation and export of `qeth_l2_discipline`. Runtime checks include L2 netdevice registration for OSA and IQD cards, MAC address changes, VLAN add/remove, multicast/promisc receive-mode updates, bridgeport sysfs role/state transitions, VNIC characteristic toggles and timeout updates, switchdev bridge learning synchronization, PNSO address notifications, and online/offline recovery preserving requested settings.
