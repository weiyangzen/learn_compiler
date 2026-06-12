# Research: sources/linux/net/bluetooth/hci_core.c

## Purpose

`hci_core.c` is the central HCI device manager for the Bluetooth stack. It tracks registered controllers, exposes legacy ioctl helpers, manages discovery caches, keys, advertising instances, monitor state, LE connection parameters, device registration and power transitions, suspend/resume, command queues, RX dispatch, and TX scheduling for HCI event, ACL, SCO, ISO, raw, and driver-private packets.

## Important APIs and Data Structures

- Global registries are `hci_dev_list`, `hci_cb_list`, and `hci_index_ida`, protected by `hci_dev_list_lock`, `hci_cb_list_lock`, and per-device locks.
- Device lifecycle APIs include `hci_alloc_dev_priv()`, `hci_register_dev()`, `hci_unregister_dev()`, `hci_release_dev()`, `hci_free_dev()`, `hci_suspend_dev()`, `hci_resume_dev()`, and `hci_reset_dev()`.
- Legacy user interfaces include `hci_inquiry()`, `hci_dev_open()`, `hci_dev_close()`, `hci_dev_reset()`, `hci_dev_reset_stat()`, `hci_dev_cmd()`, `hci_get_dev_list()`, and `hci_get_dev_info()`.
- Discovery and identity helpers include `hci_discovery_active()`, `hci_discovery_set_state()`, inquiry-cache lookup/update/dump helpers, and `hci_copy_identity_address()`.
- Key and pairing stores are manipulated through `hci_add_link_key()`, `hci_find_link_key()`, `hci_add_ltk()`, `hci_find_ltk()`, `hci_add_irk()`, `hci_find_irk_by_rpa()`, `hci_find_irk_by_addr()`, `hci_bdaddr_is_paired()`, OOB data helpers, and blocked-key helpers.
- Advertising APIs include `hci_add_adv_instance()`, `hci_add_per_instance()`, `hci_remove_adv_instance()`, `hci_adv_instances_clear()`, `hci_set_adv_instance_data()`, `hci_adv_instance_flags()`, `hci_adv_instance_is_scannable()`, and advertising-monitor add/remove helpers.
- Data and command paths include `hci_recv_frame()`, `hci_recv_diag()`, `hci_send_cmd()`, `__hci_cmd_send()`, `hci_send_acl()`, `hci_send_sco()`, `hci_send_iso()`, `hci_req_cmd_complete()`, and the `hci_rx_work`, `hci_cmd_work`, and `hci_tx_work` workers.

## Control Flow

Device allocation initializes default controller policy, LE timing, key-size limits, advertising defaults, list heads, queues, work items, command-sync state, sysfs, and discovery state. Registration assigns an HCI index and device name, creates workqueues/debugfs/rfkill, adds the device to the global list, sets setup/auto-off/default BR/EDR flags, notifies sockets, registers suspend handling, queues initial power-on setup, initializes advertising monitor state, and registers Microsoft extension state.

Power and ioctl paths get a held device by index, reject user-channel or unconfigured modes where needed, serialize controller commands with `hci_req_sync_lock()`, and use sync helpers to open, close, reset, set scan/auth/encryption/link policy, or perform inquiry. Power-on work handles setup/config completion, rfkill/unconfigured/address failure cleanup, auto-off scheduling, and management index-added notifications. Unregister removes the device from global lookup, disables workers, clears command-sync state, closes the controller, emits management/socket removal events, tears down rfkill and the device, then defers final freeing to release.

Discovery and key paths keep controller-owned caches and pairing material in HCI device lists. Inquiry updates deduplicate by BD_ADDR, maintain unknown/resolve lists, sort name-resolution candidates by RSSI, and copy legacy inquiry results to userspace. Key lookup uses RCU lists and blocked-key filtering; key add/remove helpers update link keys, LE long-term keys, IRKs, and OOB material while preserving persistence rules.

Advertising state is stored in `hdev->adv_instances` and monitor IDRs. Instance helpers allocate handles, track data-change flags, periodic advertising data, timeout/duration state, RPA expiry work, and instance flags. Monitor helpers assign local handles and optionally offload to controller-specific extension support.

RX entry points validate packet type, timestamp and enqueue SKBs, then `hci_rx_work` mirrors packets to monitor/promiscuous sockets and dispatches events, ACL, SCO, or ISO data to their protocol handlers. TX APIs add HCI headers, queue data per channel or connection, and wake `hci_tx_work`; the scheduler allocates controller credits fairly across ACL, LE, SCO/eSCO, and ISO links, detects stalled links, handles priority promotion, and sends packets through `hdev->send`. Command work sends queued command SKBs when command credits allow, tracks `sent_cmd`/`req_skb`, and arms timeout work.

## Dependencies

This file depends on Linux workqueues, RFKILL, debugfs, crypto, KCOV, firmware/property, suspend notifiers, wait queues, SRCU, RCU, IDA/IDR, SKB queues, and unaligned access helpers. Bluetooth dependencies include HCI core definitions, L2CAP, management, SMP, LEDs, Microsoft and Android extension helpers, debugfs creation hooks, codec lists, HCI event handling, SCO/ISO receive paths, and driver-specific packet processing.

## Integration Points

HCI transport drivers allocate/register devices here and supply `open`, `close`, `send`, optional diagnostic, reset, wakeup, and packet-classification callbacks. `hci_conn.c` uses device state, command APIs, connection hashes, identity/key stores, and TX credit pools maintained here. Management integrates through discovery, power, settings, suspend/resume, advertising, pairing, and index events. Monitor and raw HCI sockets observe RX/TX traffic through the mirrored packet paths. Debugfs setup is delegated through `hci_debugfs.h` during controller initialization.

## Risks

The file mixes global registry locks, per-device mutexes, SRCU lifetime protection, command-sync serialization, RCU key lists, and workqueue cancellation; ordering mistakes can cause use-after-free, deadlocks, or stale device lookup. Command timeout and ncmd timeout handling directly reset or inject hardware errors, so false positives can disrupt controllers. TX scheduling must maintain shared ACL/LE credit accounting and per-connection fairness. Key and OOB debug visibility must not bypass blocked-key filtering in runtime lookup paths. Device unregister must quiesce RX, TX, command, power, suspend, debugfs, rfkill, and management state without assuming callbacks are idle.

## Test and Build Signals

Build signals include successful Bluetooth core compilation with RFKILL, debugfs, suspend, LE, BR/EDR, ISO, SMP, monitor, and vendor-extension options. Runtime signals include correct controller registration/removal events, no leaked workqueues or IDA/IDR handles, stable ioctl behavior, inquiry cache results matching discovery state, successful power-on/off/reset/rfkill transitions, command timeout recovery, RX dispatch to event/L2CAP/SCO/ISO handlers, fair TX scheduling under mixed ACL/LE/SCO/ISO traffic, correct suspend/resume notifications, and clean teardown under unregister while traffic and commands are pending.
