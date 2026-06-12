# Research: sources/linux/net/nfc/core.c

## Purpose
`core.c` implements the NFC core device model and public driver-facing operations: device allocation/registration, power state, polling, target activation, data exchange, DEP/LLCP link state, secure elements, rfkill, target notifications, and module initialization.

## Important APIs/data structures
- `struct nfc_dev` instances are allocated by `nfc_allocate_device()` and registered with the `nfc_class`.
- Driver operation entry points are provided by `struct nfc_ops` and called through helpers such as `nfc_dev_up()`, `nfc_start_poll()`, `nfc_activate_target()`, and `nfc_data_exchange()`.
- Target state is held in `dev->targets`, `dev->active_target`, generation counters, and RF mode fields.
- DEP/LLCP integration uses `nfc_dep_link_up()`, `nfc_dep_link_down()`, `nfc_dep_link_is_up()`, `nfc_tm_activated()`, and `nfc_tm_data_received()`.
- Secure element helpers include `nfc_find_se()`, `nfc_enable_se()`, `nfc_disable_se()`, `nfc_add_se()`, `nfc_remove_se()`, `nfc_se_transaction()`, and `nfc_se_connectivity()`.
- `nfc_alloc_send_skb()` and `nfc_alloc_recv_skb()` allocate NFC-sized skb buffers with protocol headroom/tailroom.

## Control flow
Module initialization registers the NFC class, Generic Netlink interface, raw sockets, LLCP, and PF_NFC socket family in order. Device allocation validates required ops, assigns an ID, initializes the device object, LLCP/genl data, secure-element list, RF mode, target generation, and optional presence-check timer/work.

State-changing operations take the device lock, reject shutdown or invalid states, call driver ops, then update core state and notify userspace through NFC Generic Netlink. Polling starts through the driver and ends when stopped or when `nfc_targets_found()` replaces the target list and emits a notification. Activation starts optional periodic presence checks; data exchange temporarily cancels and restarts presence checks around initiator transceive.

Unregistration sends device removal notification, tears down rfkill, marks shutdown, cancels presence work, unregisters LLCP, deletes the device, and finally releases target and secure-element allocations from the class release callback.

## Dependencies
This file depends on device model, rfkill, timers/workqueues, skb allocation, NFC Generic Netlink helpers, LLCP helpers, raw socket/PF_NFC init functions, and internal NFC structures from `nfc.h`.

## Integration points
Drivers allocate/register `struct nfc_dev` through this file and receive callbacks through `struct nfc_ops`. Userspace sees device, target, DEP, target-mode, firmware, and secure-element events through NFC Generic Netlink. Socket layers use allocation helpers and data-exchange callbacks. The digital stack wraps these APIs through its `struct nfc_ops`.

## Risks
Most operations are stateful and must hold `device_lock()` while checking shutdown, polling, target, RF mode, and firmware flags. Presence-check timer/work races with deactivate, data exchange, and device removal. Target array replacement and secure-element list updates must match notification generation. skb ownership differs between initiator exchange, target-mode send, and error paths.

## Test/build signals
Build signals include successful linkage with NFC netlink, rawsock, LLCP, and PF_NFC init/exit functions. Runtime signals include device add/remove notifications, rfkill blocking forcing device down, polling start/stop transitions, target found/lost events, activate/deactivate and presence timeout behavior, DEP link up/down events, LLCP data paths, secure-element state changes, and clean unregister with timers/work canceled.
