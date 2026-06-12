# Research: sources/linux/net/ncsi/ncsi-manage.c

## Purpose

This file is the NC-SI management engine. It owns device registration, package/channel discovery, channel configuration and suspension, link reporting, request allocation and timeout handling, VLAN reconfiguration, OEM management commands, Tx channel failover, and public lifecycle APIs used by Ethernet drivers.

## Important APIs and Data Structures

Exported APIs include `ncsi_vlan_rx_add_vid()`, `ncsi_vlan_rx_kill_vid()`, `ncsi_register_dev()`, `ncsi_start_dev()`, `ncsi_stop_dev()`, `ncsi_reset_dev()`, and `ncsi_unregister_dev()`. Shared helpers include `ncsi_channel_has_link()`, `ncsi_channel_is_last()`, `ncsi_find_channel()`, `ncsi_add_channel()`, `ncsi_find_package()`, `ncsi_add_package()`, `ncsi_remove_package()`, `ncsi_find_package_and_channel()`, `ncsi_alloc_request()`, `ncsi_free_request()`, `ncsi_find_dev()`, `ncsi_process_next_channel()`, and `ncsi_update_tx_channel()`.

Core data structures are `struct ncsi_dev_priv`, `struct ncsi_package`, `struct ncsi_channel`, `struct ncsi_request`, and `struct vlan_vid`. Global state is `ncsi_dev_list` protected by `ncsi_dev_lock`.

## Control Flow

Drivers call `ncsi_register_dev()` to allocate private state, initialize request timers, register an `ETH_P_NCSI` packet handler, and add the device to the global list. `ncsi_start_dev()` either begins package/channel probing or resets an already probed device.

The worker `ncsi_dev_work()` dispatches by state major group. `ncsi_probe_channel()` deselects packages, selects each package, probes channels through CIS/GVI/GC/GLS, optionally runs Mellanox get-MAC/affinity or Intel keep-PHY paths, then checks hardware arbitration and chooses channels to configure. `ncsi_configure_channel()` selects a package, clears initial state, optionally retrieves/applies MAC, clears and sets VLAN filters, programs MAC and broadcast/multicast filters, enables Tx when appropriate, enables the channel, enables AEN, gets link status, marks the channel active, and starts monitoring. `ncsi_suspend_channel()` disables Tx/channel state and may deselect the package.

The channel monitor periodically sends GLS and, on timeout, marks link down, queues reshuffle work, and reports link loss.

## Dependencies

The file depends on `internal.h`, `ncsi-pkt.h`, `ncsi-netlink.h`, netdevice and packet APIs, workqueues, timers, spinlocks, RCU lists, VLAN callbacks, Open Firmware properties, and command/response helpers from the neighboring NC-SI files.

## Integration Points

It is the central coordinator for `ncsi-cmd.c` transmissions, `ncsi-rsp.c` response completion, `ncsi-aen.c` event reactions, and `ncsi-netlink.c` user controls. Ethernet drivers integrate through exported register/start/stop/reset/VLAN APIs and receive link state changes through the registered `handler`.

## Risks

The state machine is asynchronous and race-prone: workqueue state, request timeout, responses, AENs, VLAN kicks, and resets all mutate package/channel queues. Channel queue membership and `NCSI_CHANNEL_INVISIBLE` are used to prevent duplicate work, so list handling must remain exact. Firmware-provided filter counts drive allocations and later indexes. OEM stack-local payload buffers are passed only synchronously into `ncsi_xmit_cmd()`, which copies data into skb during the call; that assumption must hold. Reset during config is deferred through `NCSI_DEV_RESET`, so state transitions must always revisit that flag.

## Test and Build Signals

Build coverage should include base NC-SI and both OEM options toggled. Runtime signals include successful package/channel enumeration, link callback updates, active channel monitor recovery, VLAN add/remove causing reconfiguration, netlink package/channel preference causing reset/reselection, clean unregister, and correct behavior for single-channel, multi-channel, and multi-package/HWA configurations.
